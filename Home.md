```
macs-MacBook-Pro:gulp-stage2 mac$ which node
/usr/local/bin/node
macs-MacBook-Pro:gulp-stage2 mac$ which npm
/usr/local/bin/npm
macs-MacBook-Pro:gulp-stage2 mac$ http-server -p 3000
Starting up http-server, serving ./
Available on:
  http://127.0.0.1:3000
  http://192.168.0.4:3000
Hit CTRL-C to stop the server
^Chttp-server stopped.
macs-MacBook-Pro:gulp-stage2 mac$ npm init
…..
macs-MacBook-Pro:gulp-stage2 mac$ npm install gulp --save-dev

macs-MacBook-Pro:gulp-stage2 mac$ gulp -v
[16:20:00] CLI version 2.0.1
[16:20:00] Local version 4.0.0
macs-MacBook-Pro:gulp-stage2 mac$ sudo npm install -g gulp@3.9.1
Password:
macs-MacBook-Pro:gulp-stage2 mac$ sudo npm install -g gulp@4.0.0

macs-MacBook-Pro:gulp-stage2 mac$ gulp
[16:24:08] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[16:24:08] Starting 'hello'...
hello first task runner
[16:24:08] Finished 'hello' after 558 μs
[16:24:08] Starting 'default'...
This is the default task!!!!
[16:24:08] Finished 'default' after 188 μs
macs-MacBook-Pro:gulp-stage2 mac$ clear

macs-MacBook-Pro:gulp-stage2 mac$ npm install gulp-concat --save-dev

macs-MacBook-Pro:gulp-stage2 mac$ npm install bootstrap --save

macs-MacBook-Pro:gulp-stage2 mac$ npm install jquery --save

macs-MacBook-Pro:gulp-stage2 mac$ 

macs-MacBook-Pro:gulp-stage2 mac$ gulp concatScripts
[16:59:21] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[16:59:21] Starting 'concatScripts'...
[16:59:21] Finished 'concatScripts' after 11 ms
macs-MacBook-Pro:gulp-stage2 mac$ npm install gulp-uglify --save-dev

macs-MacBook-Pro:gulp-stage2 mac$ gulp concatScripts
[17:14:23] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[17:14:23] Starting 'concatScripts'...
[17:14:23] Finished 'concatScripts' after 12 ms
macs-MacBook-Pro:gulp-stage2 mac$ gulp minifyScripts
[17:15:16] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[17:15:16] Starting 'minifyScripts'...
[17:15:16] Finished 'minifyScripts' after 11 ms
macs-MacBook-Pro:gulp-stage2 mac$ npm install gulp-rename --save-dev

macs-MacBook-Pro:gulp-stage2 mac$ gulp concatScripts
[17:21:46] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[17:21:46] Starting 'concatScripts'...
[17:21:46] Finished 'concatScripts' after 12 ms
macs-MacBook-Pro:gulp-stage2 mac$ gulp minifyScripts
[17:23:09] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[17:23:10] Starting 'minifyScripts'...
[17:23:10] Finished 'minifyScripts' after 14 ms
macs-MacBook-Pro:gulp-stage2 mac$ npm install gulp-sass --save-dev

macs-MacBook-Pro:gulp-stage2 mac$  ls
css			index.html		package.json
fonts			js			scss
gulpfile.js		node_modules
img			package-lock.json
macs-MacBook-Pro:gulp-stage2 mac$ ls css/
application.css		application.css.map
macs-MacBook-Pro:gulp-stage2 mac$ rm css/application.css
macs-MacBook-Pro:gulp-stage2 mac$ ls css
application.css.map
macs-MacBook-Pro:gulp-stage2 mac$ rm css/application.css.map
macs-MacBook-Pro:gulp-stage2 mac$ ls css
macs-MacBook-Pro:gulp-stage2 mac$ ls
css			index.html		package.json
fonts			js			scss
gulpfile.js		node_modules
img			package-lock.json
macs-MacBook-Pro:gulp-stage2 mac$ rm -rf css
macs-MacBook-Pro:gulp-stage2 mac$ ls
fonts			index.html		package-lock.json
gulpfile.js		js			package.json
img			node_modules		scss

macs-MacBook-Pro:gulp-stage2 mac$ gulp compileSass
[18:03:28] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[18:03:28] Starting 'compileSass'...
[18:03:28] Finished 'compileSass' after 11 ms
macs-MacBook-Pro:gulp-stage2 mac$ gulp compileSass
[18:11:07] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[18:11:07] Starting 'compileSass'...
[18:11:07] Finished 'compileSass' after 13 ms
macs-MacBook-Pro:gulp-stage2 mac$ gulp minifyScripts
[18:11:20] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[18:11:20] Starting 'minifyScripts'...
[18:11:20] Finished 'minifyScripts' after 9.69 ms
macs-MacBook-Pro:gulp-stage2 mac$ gulp build
[18:14:30] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[18:14:30] Starting 'concatScripts'...
[18:14:30] Finished 'concatScripts' after 13 ms
[18:14:30] Starting 'minifyScripts'...
[18:14:30] Finished 'minifyScripts' after 3.72 ms
[18:14:30] Starting 'compileSass'...
[18:14:30] Finished 'compileSass' after 2.02 ms
[18:14:30] Starting 'build'...
[18:14:30] Finished 'build' after 52 μs
macs-MacBook-Pro:gulp-stage2 mac$ npm install static-server --save


macs-MacBook-Pro:gulp-stage2 mac$ node server.js
Server started on port 3000
^C
macs-MacBook-Pro:gulp-stage2 mac$ node server.js
Server started on port 3000
^C
macs-MacBook-Pro:gulp-stage2 mac$ gulp
[18:55:19] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[18:55:19] Task 'hello' is not in your gulpfile
[18:55:19] Please check the documentation for proper gulpfile formatting
macs-MacBook-Pro:gulp-stage2 mac$ gulp
[18:55:41] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[18:55:41] Starting 'concatScripts'...
[18:55:41] Finished 'concatScripts' after 16 ms
[18:55:41] Starting 'minifyScripts'...
[18:55:41] Finished 'minifyScripts' after 2.04 ms
[18:55:41] Starting 'compileSass'...
[18:55:41] Finished 'compileSass' after 1.89 ms
[18:55:41] Starting 'build'...
[18:55:41] Finished 'build' after 34 μs
[18:55:41] Starting 'default'...
This is the default task!!!!
[18:55:42] Finished 'default' after 81 ms
Server started on port 3000
^C
macs-MacBook-Pro:gulp-stage2 mac$ gulp
[18:56:09] Using gulpfile ~/Desktop/Mumtaz_RND/gulp-stage2/gulpfile.js
[18:56:09] Starting 'concatScripts'...
[18:56:09] Finished 'concatScripts' after 11 ms
[18:56:09] Starting 'minifyScripts'...
[18:56:09] Finished 'minifyScripts' after 1.82 ms
[18:56:09] Starting 'compileSass'...
[18:56:09] Finished 'compileSass' after 1.94 ms
[18:56:09] Starting 'build'...
[18:56:09] Finished 'build' after 34 μs
[18:56:09] Starting 'default'...
This is the default task!!!!
[18:56:10] Finished 'default' after 197 ms
Server started on port 3000
^C
macs-MacBook-Pro:gulp-stage2 mac$ 

```