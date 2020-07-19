The following technologies will be used on the fronted development to meet the requirements stated in [Technical requirements](https://github.com/uloureiro/transport-tickets/wiki/Technical-requirements):

### Vue.js 2
- Vue CLI
- TypeScript
- Linting with ESLint
- Sass/SCSS preprocessor
- Vue Router
- Vuex
- vue-composition-api

### Testing
- Jest (all-included modern testing framework)
- Cypress (Selenium free end-to-end test framework)
- Codecov for unit tests coverage metrics

### Project scaffolding

Vue CLI provides a built-in project scaffolding based on the configuration required during the project's creation. It already builds all the folders with example files using a well-established project pattern. The following outline reinforces the code organization that will be used for that project:

```
.
├── ...
├── src                     # Source code elements (.ts, .js and .vue).
│   ├── components          # Vue components files, usually reusable pieces of code not tightly bound to a route.
│   ├── views               # Vue views files. Usually bound to a route and one or more Vue components.
│   ├── router              # Vue router routes configurations.
│   └── store               # Vuex state management files.
└── ...
```

Even though a single file component design is preferred, two folders will be added to improve organization:

```
.
├── ...
├── src                    # Source code elements (.ts, .js and .vue)
│   ├── ...
│   ├── styles             # Sass/CSS files.
│   └── api                # External interfacing files.
└── ...
```

* styles: will hold all stylesheets/Sass files in a single place. All components should reference it from here. Additional configuration for the Sass Loader will be needed. Technical references can be found here: [Working with CSS](https://cli.vuejs.org/guide/css.html).
* api: will hold all the implementation of external API's calls, such as to the backend or any external services. The store objects will be the main ones consuming from there since all the actions and mutations are held in the store.

This means that the markup and logic can be part of the Vue components but the styles may be stored into the `styles` folder and later imported on the Vue component as a module.

### Detailing on the choices
- Using Vue along Vue CLI brings most modern web standards available out of the box
- Built-in browser compatibility configuration (with manageable polyfills)
- Using TypeScript along with Babel get us to meet ES6 standards
- Linting already available on development, building and deployment time
- Easy route management built-in with Vue Router
- Easy state management built-in with Vuex
- Composition API to start using the next-generation pattern from Vue 3
- A testing suite that supports all the automation required and covers all the needs around unit, integration and end-to-end testing