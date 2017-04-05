## Step 1. Getting Started
Environment set up with React, Babel, and webpack.

First, create a folder and cd into it. Then run yarn init:
<code>
yarn init 
</code>
Then answer the questions.


<code>
touch .gitignore && git init && git add . && git commit -m "first commit"
</code> <br/>

Add dependencies: 
<code>
yarn add react react-dom react-router
</code> <br/>
<code>
yarn add  webpack webpack-dev-server babel-core babel-loader babel-preset-es2015 babel-preset-react --dev
</code> <br/>

<code>
touch .babelrc webpack.config.js
</code> <br/>

Next, let’s create a folder for our code. We’ll call this folder source:
<code><br/>
mkdir source  
cd source
touch index.html app.js main.js
</code> <br/>
In .babelrc add the following : 
<code>
{
 "presets": [  "es2015",  "react" ]
}
</code>

from https://medium.com/@dabit3/beginner-s-guide-to-react-router-53094349669