# Configure request handler
Instead of `apiUrl`, you can customize request handler directly. 

NOTICE: **You must implement request handler if you use nuxt.js on universal mode.**

```js
// store/index.ts
import Vapi from 'nuxt-resource-based-api'
import requestCallback from '../lib/request_callback'

Vapi.setConfig({
    requestCallback
})
```

Following is default request handler (using axios).

```js
import axios from 'axios'
import pluralize from 'pluralize'

const actionToMethod = {
    index: 'get',
    show: 'get',
    create: 'post',
    edit: 'get',
    update: 'put',
    destroy: 'delete',
}

const getQueryStrings = (query: object): string => {
    return query ? '?' + Object.entries(query).map(([k, v]) => `${k}=${v}`).join('&') : ''
}

export default async (action, resource, query, headers, options, obj = {}) => {
    const apiUrl = 'https://api.awesome-task-manager.com'
    const method = actionToMethod[action]

    if (action === 'index') {
        return await axios[method](`${apiUrl}/${pluralize(resource)}${getQueryStrings(query)}`, {
            headers: headers
        })
    } else if (['create'].includes(action)) {
        return await axios[method](`${apiUrl}/${pluralize(resource)}`, obj, {
            headers: headers
        })
    } else if (['show', 'destroy'].includes(action)) {
        const path = options.isSingular ? resource : `${pluralize(resource)}/${query.id}`
        return await axios[method](`${apiUrl}/${path}`, {
            headers: headers
        })
    } else if (['edit'].includes(action)) {
        const path = options.isSingular ? `${pluralize(resource)}/edit` : `${pluralize(resource)}/${query.id}/edit`
        return await axios[method](`${apiUrl}/${path}`, {
            headers: headers
        })
    } else if (['update'].includes(action)) {
        const path = options.isSingular ? `${pluralize(resource)}` : `${pluralize(resource)}/${query.id}`
        return await axios[method](`${apiUrl}/${path}`, obj, {
            headers: headers
        })
    } else {
        throw 'Undefined action'
    }
}
```

# Configure error handler and header
```js
// lib/create_component.ts
import Vue from 'vue'
import Vapi from 'nuxt-resource-based-api'

const errorHandlerForFetch = (e: any, { store, app }: Context) => {
  if (e.response && e.response.status === 401) {
    store.dispatch('session/logout', {}, { root: true })
    app.router.push('/session/login')
  } else {
    throw e
  }
}

const createHeadersForFetch = ({ store }: Context) => {
  return {
    Authorization: store.state.session.token,
  }
}

const errorHandlerForMethods = (e: any, app: Vue) => {
  if (e.response && e.response.status === 401) {
    console.log(401)
  } else if (e === 404 || (e.response && e.response.status === 404)) {
    console.log(404)
  } else {
    throw e
  }
  return
}

const createHeadersForMethods = (app: Vue) => {
  return {
    Authorization: app.$store.state.session.token,
  }
}

export default function createComponent(resources) {
  return Vue.extend({
    fetch: Vapi.generateFetch(resources, { errorHandlerForFetch, createHeadersForFetch }),
    computed: Vapi.generateComputed(resources)
    methods: Vapi.generateMethods(resources, { createHeadersForMethods, errorHandlerForMethods })
  })
}
```