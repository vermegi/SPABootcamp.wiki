# 4. directives
## ng-checked

* checkout startpuntlab4
* Directives are markers you can put on a DOM element, which let you add specific behaviour. We'll start with a simple build-in directive ng-checked:

```
<div>
	<div><label for="Alle_Dagen"><input type="checkbox" name="Alle_Dagen" ng-model="nieuwereservatie.alle_Dagen" /> Alle dagen</label></div>
	<div><label for="Maandag"><input type="checkbox" name="Maandag" ng-checked="nieuwereservatie.alle_Dagen" ng-model="nieuwereservatie.maandag" /> Maandag</label></div>
	<div><label for="Dinsdag"><input type="checkbox" name="Dinsdag" ng-checked="nieuwereservatie.alle_Dagen" ng-model="nieuwereservatie.dinsdag" /> Dinsdag</label></div>
	<div><label for="Woensdag"><input type="checkbox" name="Woensdag" ng-checked="nieuwereservatie.alle_Dagen" ng-model="nieuwereservatie.woensdag" /> Woensdag</label></div>
	<div><label for="Donderdag"><input type="checkbox" name="Donderdag" ng-checked="nieuwereservatie.alle_Dagen" ng-model="nieuwereservatie.donderdag" /> Donderdag</label></div>
	<div><label for="Vrijdag"><input type="checkbox" name="Vrijdag" ng-checked="nieuwereservatie.alle_Dagen" ng-model="nieuwereservatie.vrijdag" /> Vrijdag</label></div>
	<div><label for="Zaterdag"><input type="checkbox" name="Zaterdag" ng-checked="nieuwereservatie.alle_Dagen" ng-model="nieuwereservatie.zaterdag" /> Zaterdag</label></div>
	<div><label for="Zondag"><input type="checkbox" name="Zondag" ng-checked="nieuwereservatie.alle_Dagen" ng-model="nieuwereservatie.zondag" /> Zondag</label></div>
</div>
```

* take a look what this does at runtime.

## datepickers with bootstrap

* Our datetime pickers don't really look like a datetime picker. For this we'll start using some directives from the angular ui bootstrap library: https://angular-ui.github.io/bootstrap/. 

* first, install angular-ui:

```
bower install angular-ui-bootstrap-bower
```

* Alter your gulp file:

```
"angularui": "angular-ui-bootstrap-bower/ui-bootstrap*.js"
```

* Run gulp:

```
gulp
```

* add the created folder to your project. 

* and add the necessary references:

```
<script src="~/Content/lib/angularui/ui-bootstrap.min.js"></script>
<script src="~/Content/lib/angularui/ui-bootstrap-tpls.min.js"></script>
```

* To be able to use this library in our application, we need to add it to our app:

```
var eventplanner = angular.module("EventPlanner", ['ui.bootstrap']);
```

* We can now change our datetime controls in Detail.cshtml: 

```
<div class="form-group">
	<label>Van:</label>
	<div style="min-height: 290px;">
		<datepicker show-weeks="true" class="well well-sm" ng-model="nieuwereservatie.beginDatumPeriode" />                
	</div>
</div>
```

* This gives you an inline datepicker, but we would rather have one that pops up:

```
<div class="form-group">
	<label>Van:</label>
	<p class=" input-group">
		<input type="text" class="form-control" datepicker-popup="dd-MM-yyyy" ng-model="nieuwereservatie.beginDatumPeriode" is-open="calendarOpened" close-text="Close"
			   ng-click="openCalendar($event)" />
		<span class="input-group-btn">
			<button type="button" class="btn btn-default" ng-click="openCalendar($event)"><i class="glyphicon glyphicon-calendar"></i></button>
		</span>
	</p>
</div>
```

* We still need to provide the openCalendar method on our scope:

```
eventplanner.controller('PeriodeCtrl', function ($scope) {
    $scope.getOverlap = function(nieuweReservatie) {
        
    };

    $scope.openCalendar = function ($event) {
        $event.preventDefault();
        $event.stopPropagation();

        $scope.calendarOpened = true;
    };
});
```

* Take a look at the result.
* Now we can add the second calendar:

```
<div class="form-group">
	<label>Van:</label>
	<p class=" input-group">
		<input type="text" class="form-control" datepicker-popup="dd-MM-yyyy" ng-model="nieuwereservatie.beginDatumPeriode" is-open="calendarOpened" close-text="Close"
			   ng-click="openCalendar($event)" />
		<span class="input-group-btn">
			<button type="button" class="btn btn-default" ng-click="openCalendar($event)"><i class="glyphicon glyphicon-calendar"></i></button>
		</span>
	</p>
</div>
<div class="form-group">
	<label>Tot:</label>
	<p class=" input-group">
		<input type="text" class="form-control" datepicker-popup="dd-MM-yyyy" ng-model="nieuwereservatie.eindDatumPeriode" is-open="calendarOpened" close-text="Close"
			   ng-click="openCalendar($event)" />
		<span class="input-group-btn">
			<button type="button" class="btn btn-default" ng-click="openCalendar($event)"><i class="glyphicon glyphicon-calendar"></i></button>
		</span>
	</p>
</div>
```

* But, hey, wait a minute, both my calendars open at the same tim, that can't be right. Can you figure out what went wrong?
* We can fix this:

```
<div class="form-group">
	<label>Van:</label>
	<p class=" input-group">
		<input type="text" class="form-control" datepicker-popup="dd-MM-yyyy" ng-model="nieuwereservatie.beginDatumPeriode" is-open="calendarVanOpened" close-text="Close"
			   ng-click="openCalendar($event, 'calendarVanOpened')" />
		<span class="input-group-btn">
			<button type="button" class="btn btn-default" ng-click="openCalendar($event, 'calendarVanOpened')"><i class="glyphicon glyphicon-calendar"></i></button>
		</span>
	</p>
</div>
<div class="form-group">
	<label>Tot:</label>
	<p class=" input-group">
		<input type="text" class="form-control" datepicker-popup="dd-MM-yyyy" ng-model="nieuwereservatie.eindDatumPeriode" is-open="calendarTotOpened" close-text="Close"
			   ng-click="openCalendar($event, 'calendarTotOpened')" />
		<span class="input-group-btn">
			<button type="button" class="btn btn-default" ng-click="openCalendar($event, 'calendarTotOpened')"><i class="glyphicon glyphicon-calendar"></i></button>
		</span>
	</p>
</div>
```

* and in our controller:

```
eventplanner.controller('PeriodeCtrl', function ($scope) {
    $scope.getOverlap = function(nieuweReservatie) {
        
    };

    $scope.openCalendar = function ($event, calendar) {
        $event.preventDefault();
        $event.stopPropagation();

        $scope[calendar] = true;
    };
});
```

* also, if we want to reuse the openCalendar function in our application, we might put it on our rootScope:

```
eventplanner.run(function($rootScope) {
    $rootScope.openCalendar = function ($event, calendar) {
        $event.preventDefault();
        $event.stopPropagation();

        $rootScope[calendar] = true;
    };
});
```

* But now you will notice another problem. You can open each calendar once, but not twice. The problem has to do with how angular handles scope. In AngularJS, a child scope normally prototypically inherits from its parent scope. If you look at your scope with batarang, you will notice that once a calendar closes, this creates a new calendarTotOpened or calendarVanOpened on the PeriodeCtrl. That's not right. 
* To fix this, you can explicitly indicate you want to use the calendar on the rootscope:

```
<input type="text" class="form-control" datepicker-popup="dd-MM-yyyy" ng-model="nieuwereservatie.eindDatumPeriode" is-open="$parent.$parent.calendarTotOpened" close-text="Close"
			   ng-click="openCalendar($event, 'calendarTotOpened')" />
```

* But this is actually not so clean. Suppose you add another controller to your hierarchy, this will break your datepickers. A better way of dealing with this, is by using an object for holding the info of opened calendars:

```
        <div class="form-group">
            <label>Van:</label>
            <p class=" input-group">
                <input type="text" class="form-control" datepicker-popup="dd-MM-yyyy" ng-model="nieuwereservatie.beginDatumPeriode" is-open="calendarVan.opened" close-text="Close"
                       ng-click="openCalendar($event, 'calendarVan')" />
                <span class="input-group-btn">
                    <button type="button" class="btn btn-default" ng-click="openCalendar($event, 'calendarVan')"><i class="glyphicon glyphicon-calendar"></i></button>
                </span>
            </p>
```

```
eventplanner.run(function ($rootScope) {
    $rootScope.openCalendar = function ($event, calendar) {
        $event.preventDefault();
        $event.stopPropagation();

        $rootScope[calendar] = {};
        $rootScope[calendar].opened = true;
    };
});
```

## autocomplete with bootstrap

* Another cool directive you will find in bootstrap ui, is the typeahead directive. We will use this to start looking for straten:

```
<div class="form-group" ng-controller="StratenCtrl">
	<p class="input-group">
		<input class="form-control" type="text" placeholder="zoek een straat" ng-model="geselecteerdeStraat"
			   typeahead="address as address.Straatnaam for address in getLocations($viewValue)" typeahead-loading="loadingLocations" />
		<span class="input-group-btn">
			<button class="btn btn-default"><i class="glyphicon glyphicon-plus"></i></button>
		</span>
		<i ng-show="loadingLocations" class="glyphicon glyphicon-refresh"></i>
	</p>
</div>
```

* We need to provide the StatenCtrl with a getLocations function:

```
eventplanner.controller('StratenCtrl', function ($scope, $http) {
    $scope.getLocations = function (val) {
        if (val === undefined || val.length < 2)
            return;

        return $http.get('/straten/straat?zoekstraat=' + val)
            .then(function (response) {
                return response.data;
            });
    }
});
```

* Look at the result in your browser: That is almost too easy!

* Now, try and add the following functionality: once someone clicks the 'plus' button of the stratendropdown, I want the selected street added in a list of streets in my periodeCtrl. 
* Once you have this, add functionality to remove streets from your list of streets.

```
<div class="form-group" ng-controller="StratenCtrl">
	<p class="input-group">
		<input class="form-control" type="text" placeholder="zoek een straat" ng-model="geselecteerdeStraat"
			   typeahead="address as address.Straatnaam for address in getLocations($viewValue)" typeahead-loading="loadingLocations" />
		<span class="input-group-btn">
			<button class="btn btn-default" ng-click="straatToevoegen(geselecteerdeStraat)"><i class="glyphicon glyphicon-plus"></i></button>
		</span>
		<i ng-show="loadingLocations" class="glyphicon glyphicon-refresh"></i>
		<ul ng-repeat="straat in toegevoegdeStraten">
			<li>{{straat.Straatnaam}} <i class="glyphicon glyphicon-remove-circle" ng-click="straatVerwijderen(straat)"></i></li>
		</ul>
	</p>
</div>
```

```
eventplanner.controller('PeriodeCtrl', function ($scope) {
    $scope.toegevoegdeStraten = [];
    $scope.getOverlap = function(nieuweReservatie) {
        
    };

    $scope.straatToevoegen = function (geselecteerdeStraat) {
        if (geselecteerdeStraat === undefined || geselecteerdeStraat.Id === undefined)
            return;
        $scope.toegevoegdeStraten.push(geselecteerdeStraat);
    };

    $scope.straatVerwijderen = function (straat) {
        var index = $scope.toegevoegdeStraten.indexOf(straat);
        $scope.toegevoegdeStraten.splice(index, 1);
    };
});
```

* This gives a little problem, if we add a street, the textbox isn't cleared. The problem is that geselecteerdeStraat lives on the StratenCtrl scope, while adding streets to our list is done in our periodeCtrl. For this, there is another trick you can use to have scopes communicate:

```
eventplanner.controller('PeriodeCtrl', function ($scope) {
    $scope.toegevoegdeStraten = [];
    $scope.getOverlap = function(nieuweReservatie) {
        
    };

    $scope.straatToevoegen = function (geselecteerdeStraat) {
        if (geselecteerdeStraat === undefined || geselecteerdeStraat.Id === undefined)
            return;
        $scope.toegevoegdeStraten.push(geselecteerdeStraat);
        $scope.$broadcast('straatGeselecteerd');
    };

    $scope.straatVerwijderen = function (straat) {
        var index = $scope.toegevoegdeStraten.indexOf(straat);
        $scope.toegevoegdeStraten.splice(index, 1);
    };
});
```

```
eventplanner.controller('StratenCtrl', function ($scope, $http) {
    $scope.getLocations = function (val) {
        if (val === undefined || val.length < 2)
            return;

        return $http.get('/straten/straat?zoekstraat=' + val)
            .then(function (response) {
                return response.data;
            });
    }

    $scope.$on('straatGeselecteerd', function () {
        $scope.geselecteerdeStraat = '';
    });
});
```

* You can now turn the datepickers on the Home/Index page to angular datepickers as well:

```
    <div class="well">
        <div class="row">
            <div class="col-md-6">
                <div class="input-group">
                    <input type="text" ng-model="datumVan" class="form-control" datepicker-popup="dd-MM-yyyy" is-open="van.opened"
                           close-text="Sluiten" ng-click="openCalendar($event, 'van')" ng-blur="Close();" ng-change="callServer()" />
                    <span class="input-group-btn">
                        <button type="button" class="btn btn-default" ng-click="openCalendar($event, 'van')"><i class="glyphicon glyphicon-calendar"></i></button>
                    </span>
                </div>
            </div>
            <div class="col-md-6">
                <div class="input-group">
                    <input type="text" ng-model="datumTot" class="form-control" datepicker-popup="dd-MM-yyyy" is-open="tot.opened"
                           close-text="Sluiten" ng-click="openCalendar($event, 'tot')" ng-blur="Close();" ng-change="callServer()" />
                    <span class="input-group-btn">
                        <button type="button" class="btn btn-default" ng-click="openCalendar($event, 'tot')"><i class="glyphicon glyphicon-calendar"></i></button>
                    </span>
                </div>
            </div>
        </div>
    </div>
```

## A table with smart-table

* Now, let's add one more directive. Our listpage loads all our events at once, it would be nicer if we had a grid that can page and do all other sorts of fancy stuff. For this we will add smart-table (http://lorenzofox3.github.io/smart-table-website/):

```
bower install angular-smart-table
```

* we will also install angular moment, to get some fancy datetime handling (http://momentjs.com/ and https://github.com/urish/angular-moment)

```
bower install angular-moment --save
```

* in our gulp file:

```
"smarttable": "angular-smart-table/dist/*.js",
"moment": "moment/min/*.js*/", 
"angularmoment": "angular-moment/angular*.js"
```

* now run gulp

```
gulp
```

* include the generated js file in your _layout.cshtml.

```
<script src="~/Content/lib/smarttable/smart-table.min.js"></script>
<script src="~/Content/lib/moment/moment-with-locales.min.js"></script>
<script src="~/Content/lib/angularmoment/angular-moment.min.js"></script>
```

*For smart-table to work, you need to add it to your application:

```
var eventplanner = angular.module("EventPlanner", ['ui.bootstrap', 'smart-table']);
```

* We can now alter our table, so it gets its data by using smart-table:

```
    <div>
        <table st-table="rowCollection" class="table table-striped" st-pipe="callServer">
            <thead>
                <tr>
                    <th class="col-md-2">Datum</th>
                    <th class="col-md-4">Titel</th>
                    <th class="col-md-2">Locaties</th>
                    <th class="col-md-2">Eigenaar</th>
                    <th class="col-md-2">Datum Beslissing</th>
                </tr>
            </thead>
            <tbody ng-show="!isLoading">

                <tr ng-repeat="row in rowCollection">
                    <td>{{row.reservatiedatum | date : 'dd-MM-yyyy'}}</td>
                    <td><a href="/Reservatie/Detail/{{row.id}}">{{row.titel}}</a></td>
                    <td>{{row.straten}}</td>
                    <td>{{row.eigenaar}}</td>
                    <td>{{row.datumBeslissing | date : 'dd-MM-yyyy'}}</td>
                </tr>
            </tbody>
            <tbody ng-show="isLoading">
                <tr>
                    <td colspan="5" class="text-center">Bezig met laden ... </td>
                </tr>
            </tbody>
            <tfoot>
                <tr>
                    <td class="text-center" st-pagination="" st-items-by-page="10" colspan="5"></td>
                </tr>
            </tfoot>
        </table>
    </div>
```

* Don't forget to add a ng-controller directive to the top div of the page:

```
<div class="col-sm-12 col-md-12 main" ng-controller="ReservatiesCtrl">
```

* Provide this controller:

```
eventplanner.controller('ReservatiesCtrl', function ($scope, reservatieSvc) {
    $scope.datumVan = moment().toJSON();
    $scope.datumTot = moment().add(1, 'month').toJSON();

    $scope.callServer = function (tableState) {
        if (tableState == undefined) {
            tableState = { pagination: { start: 0, number: 10 }, search: { predicateObject: { $: "" } } };
        }

        $scope.isLoading = true;
        var pagination = tableState.pagination;

        var start = pagination.start || 0;     // This is NOT the page number, but the index of item in the list that you want to use to display the table.
        var number = pagination.number || 10;  // Number of entries showed per page.
        var searchTerm = tableState.search.predicateObject === undefined ? '' : tableState.search.predicateObject.$;

        reservatieSvc.getReservatiesData($scope.datumVan, $scope.datumTot, start, number, searchTerm).then(function (data) {
            $scope.rowCollection = data.rows;
            tableState.pagination.numberOfPages = data.numberOfPages;  //set the number of pages so the pagination can update
            $scope.isLoading = false;
        });
    };
});
```

* And add an extra function in the ReservatieSvc:

```
        getReservatiesData: function (datumVan, datumTot, start, number, searchTerm) {
            var dfd = $q.defer();
            $http.get('/api/Reservaties/GetForDate', { params: { DatumVan: datumVan, DatumTot: datumTot, Start: start, Number: number, SearchTerm: searchTerm } })
                .success(dfd.resolve)
                .error(function (err) {
                notifier.error('Er is iets misgelopen');
            });
            return dfd.promise;
        }
```

* This should give you a nice result.
* Once a date changes in the datepickers we want to see the new data in our table:

```
ng-change="callServer()"
```

## Create a custom directive

* Now let's create a custom directive. This can be done with the directive function:

```
eventplanner.directive('evenementheader', function() {
    return {
        scope: {
            evenementInfo: '=info'
        },
        template: '{{evenementInfo.titel}} ({{evenementInfo.eigenaar}})'
    };
});
```

* You can now use this on the detail page:

```
        <h1>
            <evenementheader info="evenement"></evenementheader>
        </h1>
```

* And in the table:

```
<td><a href="/Reservatie/Detail/{{row.id}}"><evenementheader info="row"></evenementheader></a></td>
```








