# 1. Simpele hello world setup in Angular

* perform all git steps:

```
git clone https://github.com/vermegi/SPABootcamp.git
```

* cd into /src/IntroSession/EventPlanner/EventPlanner

```
npm install
bower install
gulp
```

```
git status
git add -A
git commit -m 'installed necessary packages'
```

* Checkout branch startpunt
* In your command prompt, go to folder src\IntroSession\EventPlanner\EventPlanner (this is the folder which contains the bower_components folder)

```
bower install angular --save
```

* --> angular will now be added to the bower_components folder
* Edit your gulp file so it copies angular.js 

```
gulp.task('copy', function() {
    var bower = {
        "bootstrap": "bootstrap/dist/**/*.{js,map,css,ttf,svg,woff,eot}",
        "jquery": "jquery/dist/jquery*.{js,map}",
        "toastr": "toastr/toastr.*{js,css}",
        "angular": "angular/angular.js"
    }

    for (var destinationDir in bower) {
        gulp.src(paths.bower + bower[destinationDir])
          .pipe(gulp.dest(paths.lib + destinationDir));
    }
});
```

```
gulp
```

* --> angular.js will now be copied to the content/lib folder (refresh needed in Visual Studio)
* You an now add angular.js to your _layout.cshtml file
* In About.cshtml:

```
<div class="well" ng-app>
    <div>
        <label>Name: </label>
        <input type="text" ng-model="yourName" placeholder="Enter your name here"/>
    </div>
    <hr />
    <h1 ng-show="yourName != undefined">Hello {{yourName}}</h1>
</div>
```

* you can also try:

```
<h1 ng-show="yourName != undefined">Hello {{1 + 1}}</h1>
```

* for people who want compliance, you can also use data- 
