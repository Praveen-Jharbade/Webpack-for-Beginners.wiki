In this section we will add a new file but this time css file. Webpack can bundle any kind of file: JavaScript, TypeScript, CSS, SASS, LESS, images, html, fonts, whatever. Webpack itself doesn't know what to do with a non-JavaScript file. We teach it to process such files into JavaScript with loaders. Loader is what gives webpack an understanding of how to bundle non-JavaScript files. Here we configure loaders for CSS:
Run the below command in your terminal. This will install a loader onto your machine.

`npm install css-loader style-loader`

Now we are ready to use this loader in webpack.