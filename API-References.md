
Assume you've developed API server which is providing following paths, we consider these requests are `action` to `task` resource.

| METHOD | path | action |
|:-:|:-:|:-:|
| GET | /tasks | index |
| GET | /tasks/:id | show |
| GET | /tasks/new | new |
| POST | /tasks | create |
| GET | /tasks/:id/edit | edit |
| PUT | /tasks/:id | update |
| DELETE | /tasks/:id | destroy |

In this library, you can create vuex store and vue component by specifying `action` and `resource`.

# `createStore`
## Usage
```js
import Vapi from 'nuxt-resource-based-api'

const actions = [] // e.g, ['index', 'show', 'new', 'edit', 'destroy']
const options = {}
export const { state, mutations, actions } = Vapi.createStore(
  'task', // resource name
  actions,
  options
)
```

The actions you specified generate following state/mutations/actions.

## State
| Action | State Property Name | initial value |
|:-:|:-:|:-:|
| index | tasks | `[]` |
| show | task | `undefined` |
| new | initializingTask | `undefined` |
| edit | editingTask | `undefined` |

## Mutations
| Action | Mutation Name | payloads |
|:-:|:-:|:-:|
| index | setTasks | `{ headers, query }` |
| show | setTask | `{ id, headers, query }` |
| new | setInitializingTask | `{ headers, query }` |
| edit | setEditingTask | `{ id, headers, query }` |

## Actions
| Action | Action Name | Payloads | Description |
|:-:|:-:|:-:|:-:|
| index | fetchTasks | `{ headers, query }` | Fetch resources from `/tasks`, and store it to `state.task.tasks`. |
| show | fetchTask | `{ id, headers, query }` | Fetch resources from `/task`, and store it to `state.task.task`. |
| new | initializeTask | `{ headers, query }` | Fetch resources from `/tasks/new`, and store it to `state.task.initializingTask`. |
| new/create | createTask | `{ record, headers, query }` | Send post request to `/tasks` with `record` payload. If you omit `record` payload, send `initializingTask` object. After sending request, invalidate `tasks`.  |
| edit | editTask | `{ id, headers, query }` | Fetch resources from `/tasks/:id/edit`, and store it to `state.task.editingTask`. |
| edit/update | updateTask | `{ record, headers, query }` | Send put request to `/tasks/:id` with `record` payload. If you omit `record` payload, send `editingTask` object. After sending request, invalidate `task` and `tasks`.  |
| destroy | destroyTask | `{ id, headers, query }` | Send delete request to `/tasks/:id`. After sending request, invalidate `tasks`.  |

## `options`
### `extention`
You can extend store by using `extention` option.

**sample** 

```js
export const { state, mutations, actions } = Vapi.createStore(
  'task',
  actions,
  {
    extention: {
      state: {},
      mutations: {},
      actions: {},
    }
  }
)
```

### `actionConfig`
**sample** 

```js
export const { state, mutations, actions } = Vapi.createStore(
  'me',
  ['show', 'update'],
  {
    actionConfig: {
      isSingular: true,
    }
  }
)
```
| property | default | description |
|:-:|:-:|:-:|
| useIndexActionInShowAction | true | |
| useShowActionInEditAction | true | |
| refreshPropertiesAlways | false | |
| isSingular | false | If true, changes request path. (see [this page](https://github.com/nullnull/nuxt-resource-based-api/wiki/Configuration#configure-request-handler))  |


# Create Component
You can create function to create vue component by using `generateFetch`, `generateComputed`, and `generateMethods`.

**sample**

```js
import Vue from 'vue'
import Vapi from 'nuxt-resource-based-api'

export default function createComponent(resources) {
  return Vue.extend({
    fetch: Vapi.generateFetch(resources),
    computed: Vapi.generateComputed(resources),
    methods: Vapi.generateMethods(resources)
  })
}
```

## `generateFetch`
TBF

## `generateComputed`
TBF

## `generateMethods`
TBF
