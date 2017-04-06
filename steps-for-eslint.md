A linter (ESLint) helps maintain a consistent code style. 
Let’s get started by installing the eslint node package.

at root folder (using yarn):
```bash
yarn add eslint eslint-loader  --dev
```
Now you can use the loader in your Webpack configuration (webpack.config.js). 
```js
module: {
  loaders: [
        { test: /\.js$/, loader: ['babel-loader', 'eslint-loader'], exclude: /node_modules/ },
  ]
}
```
This is fail build. so add 
```bash
touch .eslintrc
```
```json
{
  "rules": {
  }
}
```

```bash
yarn start
```
un into Parsing error: The keyword 'import' is reserved, which happens because ESLint does not know about ES6 features yet, which you might have enabled via Babel. The import statement is an ES6 feature. Let’s install Babel support that ESLint can interpret the JavaScript code.
```bash
yarn add babel-eslint --dev
```

