#6. Gulpify

Untill now we have written all of our javascript code in 1 js file. Once your application starts getting bigger, this will not be manageable anymore. There are a couple of ways in which you can organize your Angular code.

* Checkout branch startpuntlab6

* One way of organizing your angular files is by having 1 file for your app (app.js), 1 for all your controllers (controllers.js), 1 for all your services (services.js), 1 for your directives (directives.js). Split up your angular code in these 4 files. Once you've done this, you can delete the eventplanner.js file.

* If you now run the eventplanner application, you will notice it is broken. Why, because we included eventplanner.js in our _layout.cshtml file, while we now have all the angular functionality divided across multiple files. We can fix this by adding script tags per file, but there's a better way we can use, by using gulp.

* First we will need to install some extra node modules. Make sure you are in the /IntroSession/EventPlanner/EventPlanner subdirectory and then issue the following command:

```
npm install gulp-jshint gulp-concat gulp-rename gulp-uglify gulp-ng-annotate --save-dev
```

* This installs a couple of extra node modules we can start using in our gulp file.

* In the gulp file, start by requiring gulp-concat:

```
var gulp = require('gulp'),
    del = require('del'),
    concat = require('gulp-concat');
```

* Gulp-concat is a task which can concatenate a bunch of files into 1 file. 
* Next we will create a new gulp task for concatenating our files:

```
gulp.task('appscripts', function() {
    gulp.src('./Content/app/**/*.js')
        .pipe(concat('eventplanner.js'))
        .pipe(gulp.dest('./Content/dist'));
});
```

* And last, we will make sure this task runs when we run our default gulp task:

```
gulp.task('default', ['copy'], function () {
    gulp.start('appscripts');
});
```

* Now run gulp:

```
gulp
```

* You will notice a /dist directory will get created with our eventplanner.js file, which contains all angular code we have thus far. 
* Alter the path to your eventplanner.js file in the _Layout.cshtml file and run the application, verything should still work just fine.
* You can also have jshint check the correctness of your JavaScript:

```
var gulp = require('gulp'),
    del = require('del'),
    concat = require('gulp-concat'),
    jshint = require('gulp-jshint');
```

```
gulp.task('appscripts', function() {
    gulp.src('./Content/app/**/*.js')
        .pipe(jshint())
        .pipe(jshint.reporter('default'))
        .pipe(concat('eventplanner.js'))
        .pipe(gulp.dest('./Content/dist'));
});
```

* If you run gulp, you will see some errors in our JavaScript files. Can you fix them?
* Run gulp again and check if there are no errors left.
* You can also minify your javascript files with gulp:

```
rename = require('gulp-rename'),
uglify = require('gulp-uglify');
```

```
gulp.task('appscripts', function() {
    gulp.src('./Content/app/**/*.js')
        .pipe(jshint())
        .pipe(jshint.reporter('default'))
        .pipe(concat('eventplanner.js'))
        .pipe(gulp.dest('./Content/dist'))
        .pipe(rename({ suffix: '.min' }))
        .pipe(uglify())
        .pipe(gulp.dest('./Content/dist'));
});
```

* You will notice an eventplanner.min.js file gets created with minified JavaScript.
* Let's replace our eventplanner.js file in _Layout.cshtml to use the minified version.
* Next, run the application and check if this works. The application seems to be broken. The reason is the minification step, it renames your $scope and other parameters Angular needs for its injection step. 
* We can fix this by adding another gulp step, ngAnnotate:

```
annotate = require('gulp-ng-annotate')
```

```
gulp.task('appscripts', function() {
    gulp.src('./Content/app/**/*.js')
        .pipe(annotate())
        .pipe(jshint())
        .pipe(jshint.reporter('default'))
        .pipe(concat('eventplanner.js'))
        .pipe(gulp.dest('./Content/dist'))
        .pipe(rename({ suffix: '.min' }))
        .pipe(uglify())
        .pipe(gulp.dest('./Content/dist'));
});
```

* Take a look at the eventplanner.js file and see what it did to your controllers. 

```
eventplanner.controller('DetailEvenementCtrl', function ($scope, reservatieSvc) { //...
```

became

```
eventplanner.controller('DetailEvenementCtrl', ["$scope", "reservatieSvc", function ($scope, reservatieSvc) { //...
```

* There's a couple of other interesting gulp tasks you can use in combination with angular, like gulp-angular-templatecache, but I'll leave it up to you to play around with them.
* At this point, we need to run gulp each time from the commandline each time our files change. You can use a watch task to automate this for you. You give it a directory, or files to watch and a task it needs to execute when there are changes:

```
gulp.task('watch', function () {
    gulp.watch('./Content/app/**/*.js', ['appscripts']);
});
```

* You can now run this specific task from the command line:

```
gulp watch
```

* Now run your application, make a change in one of your javascript files en check wether your application has this change. For instance in your directive:

```
eventplanner.directive('evenementheader', function () {
    return {
        scope: {
            evenementInfo: '=info'
        },
        template: 'tralala {{evenementInfo.titel}} ({{evenementInfo.eigenaar}})'
    };
});
```

* You can now reorder your JavaScript files in ways that might make more sense for your application. For instance per feature. 
