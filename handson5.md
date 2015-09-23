#5. Routing

* We will now add routing between our list and details page. For this add the angular-route module:

```
bower install angular-route
```

* Add this to your gulp file:

```
"route": "angular-route/angular-route*.js"
```

* And run gulp:

```
gulp
```

* Add the necessary files to your _Layout.cshtml file

```
<script src="~/Content/lib/route/angular-route.min.js"></script>
```

* We will now add routing to our app:

```
var eventplanner = angular.module("EventPlanner", ['ui.bootstrap', 'smart-table', 'ngRoute']);
```

* Next, we will configure routing:

```
eventplanner.config(['$httpProvider', '$routeProvider', function ($httpProvider, $routeProvider) {
    //$httpProvider stuff left out for brevity

    $routeProvider
        .when('/evenementen', {
            templateUrl: '/Content/app/partials/evenementlist.html',
            controller: 'ReservatiesCtrl'
        })
        .otherwise({
            redirectTo: '/evenementen'
        });
}]);
```

* Create a partials folder under your app folder and add an evenementlist.html file.
* Copy over all content of the Index.cshtml page. You can leave out the ng-controller directive.
* Now alter your Index.cshtml page so it only contains:

```
@{
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<div ng-view></div>
```

* Run the application, you will still get to see your list of evenementen.
* Now we'll add routing to the detail page through angular:

```
$routeProvider
	.when('/evenementen', {
		templateUrl: '/Content/app/partials/evenementlist.html',
		controller: 'ReservatiesCtrl'
	})
	.when('/evenement/:evenementId', {
		templateUrl: '/Content/app/partials/evenement.html',
		controller: 'ReservatieDetailCtrl'
	})
	.otherwise({
		redirectTo: '/evenementen'
	});
```

* We will need to alter the a tag on our list page:

```
<td><a href="#/evenement/{{row.id}}"><evenementheader info="row"></evenementheader></a></td>
```

* Now create a evenement.html page in your partials folder with all the content of the Detail.cshtm page (without the top @ part).
* Last thing will be changing the init function to use the parameters present in the route:
```
<div ng-controller="DetailEvenementCtrl" ng-init="init()" ng-cloak>
```
* Add and use the routeParams service to get the values:
```
eventplanner.controller('DetailEvenementCtrl', function($scope, $routeParams, reservatieSvc) {
```
```
$scope.init = function () {
	reservatieSvc.getReservatieData($routeParams.evenementId)
		.then(function(data) {
			$scope.evenement = data.evenement;
			$scope.reservatieData = data.reservatieData;
		});
};
```

* That's it, should run fine. 
