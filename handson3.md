#3. About scope

* Chackout branch startpuntlab3
* Take a look at:

```
eventplanner.config(['$httpProvider', function ($httpProvider) {
    //initialize get if not there
    if (!$httpProvider.defaults.headers.get) {
        $httpProvider.defaults.headers.get = {
            'foobar': new Date().getTime()
        };
    }

    // Answer edited to include suggestions from comments
    // because previous version of code introduced browser-related errors

    //disable IE ajax request caching
    $httpProvider.defaults.headers.get['If-Modified-Since'] = 'Mon, 26 Jul 1997 05:00:00 GMT';
    // extra
    $httpProvider.defaults.headers.get['Cache-Control'] = 'no-cache';
    $httpProvider.defaults.headers.get['Pragma'] = 'no-cache';
}]);
```

We will now only show the bottom part of the detail page once the user clicks a button.

* In detail.cshtml:

```
<div class="well">
	<h2>Dagen</h2>
	<ul ng-repeat="reservatieDatum in reservatieData track by $index">
		<li>{{reservatieDatum | date : 'dd-MM-yyyy'}}</li>
	</ul>
	<button type="button" class="btn btn-default" ng-click="nieuwePeriodeToevoegenVisibility.visible = true" ng-show="!nieuwePeriodeToevoegenVisibility.visible"><i class="glyphicon glyphicon-plus"></i> Nieuwe periode toevoegen</button>
</div>
```

* Wrap the entire page in a div:

```
<div ng-controller="ReservatieDetailCtrl">
```

* Provide this controller:

```
eventplanner.controller('ReservatieDetailCtrl', function ($scope) {
    $scope.nieuwePeriodeToevoegenVisibility = {
        visible: false
    };
});
```

* On the periode-div: 

```
<div class="well" ng-show="nieuwePeriodeToevoegenVisibility.visible">
```

* Try this out, it will show the bottom div only once the button is clicked.
* If you're using Chrome you can install the Batarang-stable plugin, to get a sense of what's on your scope.

* On the periode-div you can now create a new controller and databind every field to a property of the 'nieuwereservatie' model on your scope. Also, when we click the button, we're going to use the nieuweReservatie to get possible overlap from our service (try this for yourself first):

```
<div class="well" ng-controller="PeriodeCtrl" ng-show="$parent.nieuwePeriodeToevoegenVisibility.visible">
	<div class="form-group">
		<label>Van:</label>
		<input type="text" class="form-control" ng-model="nieuwereservatie.beginDatumPeriode" />
	</div>
	<div class="form-group">
		<label>Tot:</label>
		<input type="text" class="form-control" ng-model="nieuwereservatie.eindDatumPeriode" />
	</div>
	<div class="form-group">
		<p class="input-group">
			<input class="form-control" type="text" placeholder="zoek een straat" />
			<span class="input-group-btn">
				<button class="btn btn-default"><i class="glyphicon glyphicon-plus"></i></button>
			</span>
		</p>
	</div>
	<div>
		<div><label for="Alle_Dagen"><input type="checkbox" name="Alle_Dagen" ng-model="nieuwereservatie.alle_Dagen" /> Alle dagen</label></div>
		<div><label for="Maandag"><input type="checkbox" name="Maandag" ng-model="nieuwereservatie.maandag" /> Maandag</label></div>
		<div><label for="Dinsdag"><input type="checkbox" name="Dinsdag" ng-model="nieuwereservatie.dinsdag" /> Dinsdag</label></div>
		<div><label for="Woensdag"><input type="checkbox" name="Woensdag" ng-model="nieuwereservatie.woensdag" /> Woensdag</label></div>
		<div><label for="Donderdag"><input type="checkbox" name="Donderdag" ng-model="nieuwereservatie.donderdag" /> Donderdag</label></div>
		<div><label for="Vrijdag"><input type="checkbox" name="Vrijdag" ng-model="nieuwereservatie.vrijdag" /> Vrijdag</label></div>
		<div><label for="Zaterdag"><input type="checkbox" name="Zaterdag" ng-model="nieuwereservatie.zaterdag" /> Zaterdag</label></div>
		<div><label for="Zondag"><input type="checkbox" name="Zondag" ng-model="nieuwereservatie.zondag" /> Zondag</label></div>
	</div>
	<button type="submit" class="btn btn-success" ng-click="getOverlap(nieuwereservatie)">Periode toevoegen</button>
</div>
```

* ook in js:

```
eventplanner.controller('PeriodeCtrl', function($scope) {
    $scope.getOverlap = function(nieuweReservatie) {
        
    };
});
```

* Take a look at your scope in batarang again.
