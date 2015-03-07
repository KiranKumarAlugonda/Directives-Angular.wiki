Welcome to the Directives-Angular wiki!

#Directives in Angular


There are four types of ways in which a directive

###1.Specifying a Directive in attribute
###2.Specifying using custom tag

##Creating a Directive 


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