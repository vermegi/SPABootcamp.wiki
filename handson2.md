# 2. A first controller and view

* Checkout branch startpuntlab2
* In layout.cshtml we link the app with our template:

```
<div class="container-fluid" ng-app="EventPlanner">
    @RenderBody()
</div>
```

* In Content/app/eventplanner.js we create our app module:

```
var eventplanner = angular.module("EventPlanner", []);
```

* don't forget to include this file in your _layout.cshtml page.

* in detail.cshtml we indicate we want to use an angular controller and we indicate all fields we want to link to our model:

```
<div ng-controller="DetailEvenementCtrl">
    <h1>{{evenement.titel}}</h1>
    <div class="well">
        <h2>Detail</h2>
        <input type="hidden" ng-model="evenement.id"/>
        <div class="form-group">
            <label>Eigenaar: </label>
            {{evenement.eigenaar}}
        </div>
        <div class="form-group">
            <label>Omschrijving:</label>
            <textarea class="form-control" rows="10">{{evenement.omschrijving}}</textarea>
        </div>

        <div class="form-group">
            <input type="checkbox" ng-model="evenement.muziekVergunning" />
            <span>Muziek?</span>
        </div>
        <button type="submit" class="btn btn-success" ng-click="detailEvenementOpslaan()">Omschrijving opslaan</button>
    </div>

    <div class="well">
        <h2>Dagen</h2>
        <ul ng-repeat="reservatieDatum in evenement.reservatieData">
            <li>{{reservatieDatum}}</li>
        </ul>
    </div>
</div>
```

* in content/app/eventplanner.js we create our controller with a static model:

```
var eventplanner = angular.module("EventPlanner", []);

eventplanner.controller('DetailEvenementCtrl', function ($scope) {
    $scope.evenement = {
        titel: "titel van het evenement",
        id: 123,
        eigenaar: 'de eigenaar',
        omschrijving: 'een vreed lange omschrijving van je yada dada',
        muziekVergunning: true,
        reservatieData: ["21/10/1980", "30/5/2015", "27/8/2015"]
    };
    $scope.detailEvenementOpslaan = function () {
        
    };
});
```

* You can try this out by running the application. You should be able to see the evenement details if you go to the details page.

* Since our view doesn't use anything anymore from our controller action, we will now alter this:

```
        public ActionResult Detail(int Id)
        {
            return View(Id);
        }
```

* The detail.cshtml page now has a different model type:

```
@model Int32
```

* we initialise our controller with this model:

```
	<div ng-controller="DetailEvenementCtrl" ng-init="init(@Model)">
```

* in our angular controller, we add a reference to the $http module:

```
	eventplanner.controller('DetailEvenementCtrl', function ($scope, $http) { //... and the rest
```

* and we provide an init method on our scope:

```
    $scope.init = function(evenementId) {
        $http.get('/api/Reservatie/GetReservatieData', { params: { EvenementId: evenementId } })
            .success(function (data) {
                $scope.evenement = data.evenement;
            })
            .error(function() {
                alert("something went wrong");
        });
    };
```

* This gives no results, since we use different casing in our JavaScript and .Net code. To solve this, we add the following to the Global.asax file:

```
GlobalConfiguration.Configuration.Formatters.JsonFormatter.SerializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver();
````

* This gives a better result. Now we only need to alter our reservatiedata.

```
<div ng-controller="DetailEvenementCtrl" ng-init="init(@Model)">
    <h1>{{evenement.titel}}</h1>
    <div class="well">
        <h2>Detail</h2>
        <input type="hidden" ng-model="evenement.id"/>
        <div class="form-group">
            <label>Eigenaar: </label>
            {{evenement.eigenaar}}
        </div>
        <div class="form-group">
            <label>Omschrijving:</label>
            <textarea class="form-control" rows="10">{{evenement.omschrijving}}</textarea>
        </div>

        <div class="form-group">
            <input type="checkbox" ng-model="evenement.muziekVergunning" />
            <span>Muziek?</span>
        </div>
        <button type="submit" class="btn btn-success" ng-click="detailEvenementOpslaan()">Omschrijving opslaan</button>
    </div>

    <div class="well">
        <h2>Dagen</h2>
        <ul ng-repeat="reservatieDatum in reservatieData track by $index">
            <li>{{reservatieDatum | date : 'dd-MM-yyyy'}}</li>
        </ul>
    </div>
</div>
```

```
$scope.init = function (evenementId) {
	$http.get('/api/Reservatie/GetReservatieData', { params: { EvenementId: evenementId } })
		.success(function (data) {
			$scope.evenement = data.evenement;
			$scope.reservatieData = data.reservatieData;
		})
		.error(function() {
			alert("something went wrong");
	});
};
```

* In fact, it's not really clean to make http requests directly from our controller:

```
eventplanner.controller('DetailEvenementCtrl', function ($scope, reservatieSvc) {
    $scope.evenement = { };

    $scope.detailEvenementOpslaan = function () {
        
    };

    $scope.init = function (evenementId) {
        reservatieSvc.getReservatieData(evenementId).then(function(data) {
            $scope.evenement = data.evenement;
            $scope.reservatieData = data.reservatieData;
        });
    };
});

eventplanner.factory('reservatieSvc', function($http, $q) {
    return {
        getReservatieData: function (evenementId) {
            var dfd = $q.defer();
            $http.get('/api/Reservatie/GetReservatieData', { params: { EvenementId: evenementId } })
                .success(dfd.resolve)
                .error(function () {
                    alert("something went wrong");
                });
            return dfd.promise;
        }
    }
});
```

(for more info on the $q provider, take a look at https://docs.angularjs.org/api/ng/service/$q and https://github.com/kriskowal/q)

* ok, this works, now we want to save our changes:

```
    $scope.detailEvenementOpslaan = function() {
        reservatieSvc.detailsEvenementOpslaan($scope.evenement);
    };
```

```
eventplanner.factory('reservatieSvc', function($http, $q) {
    return {
        getReservatieData: function (evenementId) {
            var dfd = $q.defer();
            $http.get('/api/Reservatie/GetReservatieData', { params: { EvenementId: evenementId } })
                .success(dfd.resolve)
                .error(function () {
                    alert('something went wrong!');
                });
            return dfd.promise;
        },
        detailsEvenementOpslaan: function (evenement) {
            $http.post("/api/Reservatie/OmschrijvingAanpassen", evenement)
                .success(function() {
                    alert('changes saved succesfully');
                })
                .error(function () {
                    alert("something went wrong");
                });
        }
    }
});
```

* When you now try and alter the omschrijving of an evenement and save this, you will see, after a refresh, nothing really changed. If you place a breakpoint in the MVC action, you will notice this ation gets hit, but if you look at the Omschrijving property, it still holds the old data. That is because we don't use ng-model for our omschrijving:

```
<textarea class="form-control" rows="10" ng-model="evenement.omschrijving"></textarea>
```

* This now works as well, but it would be nice if we'd get a nice toastr message instead of the JavaScript alert:

```
eventplanner.value('toastr', toastr);
eventplanner.factory('notifier', function (toastr) {
    toastr.options = {
        "closeButton": false,
        "debug": false,
        "newestOnTop": false,
        "progressBar": false,
        "positionClass": "toast-top-right",
        "preventDuplicates": false,
        "onclick": null,
        "showDuration": "300",
        "hideDuration": "1000",
        "timeOut": "5000",
        "extendedTimeOut": "1000",
        "showEasing": "swing",
        "hideEasing": "linear",
        "showMethod": "fadeIn",
        "hideMethod": "fadeOut"
    };
    return {
        notify: function (msg) {
            toastr["success"](msg, "");
        },
        error: function (msg) {
            toastr["error"](msg, "");
        }
    }
});
```

* Now we can use notifer everywhere instead of alert.

```
eventplanner.factory('reservatieSvc', function($http, $q, notifier) {
    return {
        getReservatieData: function (evenementId) {
            var dfd = $q.defer();
            $http.get('/api/Reservatie/GetReservatieData', { params: { EvenementId: evenementId } })
                .success(dfd.resolve)
                .error(function () {
                    notifier.error('something went wrong!');
                });
            return dfd.promise;
        },
        detailsEvenementOpslaan: function (evenement) {
            $http.post("/api/Reservatie/OmschrijvingAanpassen", evenement)
                .success(function() {
                    notifier.notify('changes saved succesfully');
                })
                .error(function () {
                    notifier.error("something went wrong");
                });
        }
    }
});
```

* You can now also remove the default evenement data we added at the beginning.
* There's one more problem:FOUC (flash of unstyled content). Let's get rid of this: 

* Add a custom.css file with in it:

```
[ng\:cloak], [ng-cloak], .ng-cloak {
  display: none !important;
}
```

* Add this file in the header of your _Layout.cshtml file.
* And now use the ng-cloak attribute at 'smart' places. Play around with this and see the results.

* we can also remove the last remaining input type hidden, since this data is present on our model.

* There might still be a caching issue in IE, but this will be solved in the next handson.