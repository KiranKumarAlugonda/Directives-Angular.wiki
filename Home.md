Welcome to the Directives-Angular wiki!

#Directives in Angular


There are four types of ways in which a directive

###1.Specifying a Directive in attribute
###2.Specifying using custom tag

##Creating a basic Directive 


_Index.html_


     <!DOCTYPE html>
      <html ng-app="app">

      <head>
        <script data-require="angular.js@*" data-semver="1.4.0-beta.5" src="https://code.angularjs.org/1.4.0-beta.5/angular.js"></script>
        <link rel="stylesheet" href="style.css" />
        <script src="script.js"></script>
      </head>

      <body ng-controller="mainCtrl">
        <h1>Hello Plunker!</h1>
        <div user-info-card></div>
      </body>

    </html>


_script.js_


    angular.module('app').directive('userInfoCard',function(){
      return{
       template: "User Info Card"
      }
     });


##Creating a directive and a user object to display the content


Use the same index.html as used above but adding a new scope object to display the content as below:

    angular.module('app').controller('mainCtrl',function($scope){
      $scope.user = {
       name: 'Kiran Kumar'
      }
    });

    angular.module('app').directive('userInfoCard',function(){
      return{
       template: "Name:{{user.name}}"
     }
     });

we will see the output as:

    Hello Plunker!

    Name:Kiran Kumar


##Adding some more data to the user object

    angular.module('app').controller('mainCtrl',function($scope){
      $scope.user = {
      name: 'Kiran Kumar',
      address:{
      street: 'PO Box',
      city:'Webster',
      planet:'earth'
      
      }
     }
    });

    angular.module('app').directive('userInfoCard',function(){
     return{
      template: "Name:{{user.name}}<br />Adress:<br />{{user.address.street}}<br />{{user.address.city}}<br />{{user.address.planet}}"
     }
    });

We get the output as:

     Hello Plunker!

     Name:Kiran Kumar
   
     Adress:
   
     PO Box
   
     Webster
  
     earth


##Using show directive to hide the fields which do not have data


In the above output we have seen address object, but if the address object is empty we can hide that object(Adress) using ng-show directive

If the ng-show is not used we would see like this, if there is no Address object:
Hello Plunker!

    Name:Kiran Kumar
    Adress:


For that we have to wrap the 'Address' element inside the div and use `ng-show` and use `ng-show='!!user.address'`. 


    angular.module('app').controller('mainCtrl',function($scope){
      $scope.user = {
      name: 'Kiran Kumar'
      }
    });

    angular.module('app').directive('userInfoCard',function(){
     return{
      template: "Name:{{user.name}}<br /><div ng-show='!!user.address'>Adress:<br />   {{user.address.street}}<br />{{user.address.city}}<br />{{user.address.planet}}</div>"
      }
    });


We will see the output as, without the Address coloumn:

     Hello Plunker!

     Name:Kiran Kumar


##Using `ng-repeat` to display list of friends


    angular.module('app').controller('mainCtrl',function($scope){
      $scope.user = {
        name: 'Kiran Kumar',
        address:{
        street: 'PO Box',
        city:'Webster',
        planet:'earth'
        },
       friends:[
        'frnd1',
        'chris',
        'martha'
        ]
      }
     });

    angular.module('app').directive('userInfoCard',function(){
      return{
      template: "Name:{{user.name}}<br /><br /><div>Adress:<br />{{user.address.street}}<br />  {{user.address.city}}<br />{{user.address.planet}}</div></br><div ng-repeat='friend in user.friends'>{{friend}}</div>"
      }
    });

We will see the output as:
    Name:Kiran Kumar

   Adress:

   PO Box

   Webster

   earth
 
   frnd1

   chris

   martha


##Creating external template and loading it using 'templateUrl'


Create a new file `userInfoCard.html`


Include this in script.js `templateUrl:userInfoCard.html`

Remove the template code that was there in script.js and put that in the userInfoCard.html


_userInfoCard.html_

    Name:{{user.name}}<br /><br />
    <div ng-show='!!user.address'>Adress:<br />
      {{user.address.street}}<br />
      {{user.address.city}}<br />
      {{user.address.planet}}
    </div><br />
     <div> Friends:
      <div ng-repeat='friend in user.friends'>
      {{friend}}
     </div>
    </div>

