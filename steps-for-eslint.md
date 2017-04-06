A linter (ESLint) helps maintain a consistent code style. 
Let’s get started by installing the eslint node package.

at root folder:
<code>
npm install eslint eslint-loader  --save-dev
</code>
Now you can use the loader in your Webpack configuration. 
<code>
module: {
  loaders: [
        { test: /\.js$/, loader: ['babel-loader', 'eslint-loader'], exclude: /node_modules/ },
  ]
}
</code>
This is fail build. so add 
<code>
touch .eslintrc
</code> </br>
<code>
{
  "rules": {
  }
}
</code>