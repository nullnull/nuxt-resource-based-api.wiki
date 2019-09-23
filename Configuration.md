# Configure request handler
Instead of `apiUrl`, you can customize request handler directly. Following is an example to implement request handler (this is default behavior).

```js
// store/index.ts
import Vapi from 'nuxt-resource-based-api'
import requestCallback from 'lib/request_callback'

Vapi.setConfig({
    requestCallback
})
```

```js
// lib/request_callback.ts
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

const requestCallback = async (action, resource, query, headers, options, obj = {}) => {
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

# Configure error handler

# Configure header handler