A linter (ESLint) helps maintain a consistent code style. 
Let’s get started by installing the eslint node package.

at root folder:
```bash
npm install eslint eslint-loader  --save-dev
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