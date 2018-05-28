### upgrade dependencies
`
yarn upgrade react@^16.4.0 react-dom@^16.4.0 react-hot-loader@^2.0.0-alpha react-router@^3.2.1
`

### remove useless dependencies
`
yarn remove rewire-webpack
`

### upgrade app.js
change `ReactDOM.render` to `ReactDOM.hydrate`
