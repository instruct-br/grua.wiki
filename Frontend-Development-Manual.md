![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)

If you would like to contribute with GRUA's front-end, please follow this manual.
Thank you for contributing!

## Which folder to modify
Inside the folder `webapp`, there is a folder called `frontend` where you can find GRUA's `assets` and `templates`.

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
* The project uses BEM methodology for classes in HTML and CSS;
* CSS does not use any framework and is developed using SASS;
* Avoid using third-party JS libraries;
* JS development should be using ES6+;
