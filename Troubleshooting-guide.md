# SASS
If you getting the error `Error: ENOENT: no such file or directory, scandir '**/node_modules/node-sass/vendor'` or related to `node-sass` module, you can fix it by installing and rebuilding `node-sass` for your platform:
```bash
npm update
npm install
nodejs node_modules/node-sass/scripts/install.js
npm rebuild node-sass
```

# Image optimization
If you getting trouble with image optimization module `gulp-imagemin`, you need to make sure that all dependencies for your platform were satisfied. E.g. on Ubuntu, you have to install additional module `optipng-bin`:
```bash
npm install optipng-bin
npm rebuild
```

## Setup imagemin on Windows 10
For Windows 10 platform, you have to build image min from the library folder:
```
cd node_modules\gulp-imagemin
npm i
```