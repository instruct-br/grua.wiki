If you would like to contribute with GRUA's front-end, please follow this manual.
Thank you for contributing!

## Which folder to modify
Inside the folder `webapp`, there is a folder called `frontend` where you can find GRUA's `assets` and `templates`.

## Generate Assets Locally
Frontend static assets are mapped with local files in the development containers.
To generate assets locally you need to install JS dependencies: _[npm 6.4.1](https://www.npmjs.com/)_ and _[node v8.12.0](https://nodejs.org/en/)_.
These assets can be created with:
```
cd webapp/
npm install
npm run build
cd ..
```

## Watch changes from `scss` and `js`
If your environment is already ready for development, to watch the changes in the scss files and the js files, the commands are as follows (make sure you are inside the `webapp` folder):
```bash
npm run watch:scss
```
```bash
npm run watch:js
```

## Important to know
* Development and build uses NPM Scripts that can be evaluated and configured in Package-json;
* The project uses _[BEM](https://en.bem.info/methodology/)_ methodology for classes in HTML and CSS;
* CSS does not use any framework and is developed using _[SASS](https://sass-lang.com/)_;
* Avoid using third-party JS libraries;
* JS development should be using ES6+.

## OBS
There is a work in progress, to separate the front end from the back end, using the _[Vue.js](https://vuejs.org/)_ framework.
