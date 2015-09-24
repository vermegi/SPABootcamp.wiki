#7. Testing

* We will now add testing to our application. Checkout startpuntlab7.
* We will start by installing karma, a productiv test environment:

```
npm install karma --save-dev
```

* Next we will install the jasmine plugin and the necessary browser launcher:

```
npm install karma-jasmine karma-chrome-launcher --save-dev
```

* Also you might want to globally install the karma cli. This will give you the ability to run karma from the command line:

```
npm install -g karma-cli
```

* Next we will configure karma. For this run:

```
karma init my.conf.js
```

```
Which testing framework do you want to use ?
Press tab to list possible options. Enter to move to the next question.
> jasmine

Do you want to use Require.js ?
This will add Require.js plugin.
Press tab to list possible options. Enter to move to the next question.
> no

Do you want to capture any browsers automatically ?
Press tab to list possible options. Enter empty string to move to the next question.
> Chrome
>

What is the location of your source and test files ?
You can use glob patterns, eg. "js/*.js" or "test/**/*Spec.js".
Enter empty string to move to the next question.
>

Should any of the files included by the previous patterns be excluded ?
You can use glob patterns, eg. "**/*.swp".
Enter empty string to move to the next question.
>

Do you want Karma to watch all the files and run the tests on change ?
Press tab to list possible options.
> yes
```

* This will generate a my.conf.js file. Alter the files section of this file, so it includes all the files we need for our tests:


* We can now add tasks to our gulp file that can run the tests we will start adding later on.
* We will use the gulp-karma plugin, angular-mocks is also needed:

```
npm install gulp-karma --save-dev
bower install angular-mocks -save-dev
```

```
karma = require('gulp-karma')
```

```
var testfiles = [
    './Content/lib/angular/angular.js',
    './Content/lib/angularmocks/angular-mocks.js',
    './Content/lib/toastr/toastr.js',
    './Content/lib/angularui/ui-bootstrap.js',
    './Content/lib/angularui/ui-bootstrap-tpls.js',
    './Content/lib/smarttable/smart-table.js',
    './Content/lib/route/angular-route.js',
    './Content/dist/eventplanner.js',
    './Content/test/**/*.js'
];

gulp.task('test', function () {
    return gulp.src(testfiles)
        .pipe(karma({
            configFile: __dirname + '/my.conf.js',
            action: 'run'
        }));
});

gulp.task('runtests', function () {
    gulp.src(testfiles)
      .pipe(karma({
          configFile: 'my.conf.js',
          action: 'watch'
      }));
});
```

* You can test this gulp task:

```
gulp runtests
```

* This will tell us there are no tests to run yet.
* Let's add a first test, just to check wether our setup is working as expected. Add a file FirstTest.js in a tests folder under the Content folder and add the following:

```
describe("A suite", function () {
    it("contains spec with an expectation", function () {
        expect(true).toBe(false);
    });
});
```

* This will give you one failing test.
* Now alter the test you just written, so that it expects true to be true:

```
describe("A suite", function () {
    it("contains spec with an expectation", function () {
        expect(true).toBe(true);
    });
});
```

* You should see your change being picked up and the test rerun.
* We will now add an actual test. Add a file named, Given_the_PeriodeCtrl.js and add a first test:

```
describe("The PeriodeCtrl", function () {
    beforeEach(module("EventPlanner"));
    
    var $controller;

    beforeEach(inject(function(_$controller_) {
        $controller = _$controller_;
    }));

    describe('$scope.toegevoegdeStraten', function () {
        it('adds a straat to the toegevoegdeStraten', function() {
            var $scope = {
                $broadcast: function(){}
            };
            var controller = $controller('PeriodeCtrl', { $scope: $scope });
            $scope.straatToevoegen({naam:"een straat", Id: 123});
            expect($scope.toegevoegdeStraten.length).toBe(1);
        });
    });
});
```

* This test succeeds. 
* You an now start expanding your tests. 