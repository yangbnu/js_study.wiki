惰性单例模式 

```JavaScript
var mySingleton = (function () {

          // Instance stores a reference to the Singleton
          var instance;

          function init() {

            // Singleton

            // Private methods and variables
            function privateMethod(){
                console.log( "I am private" );
            }

            var privateVariable = "Im also private";

            var privateRandomNumber = Math.random();

            return {

              // Public methods and variables
              publicMethod: function () {
                console.log( "The public can see me!" );
              },

              publicProperty: "I am also public",

              getRandomNumber: function() {
                return privateRandomNumber;
              }

            };

          }; // end of  function init

          return {

            // Get the Singleton instance if one exists
            // or create one if it doesn't
            getInstance: function () {

              if ( !instance ) {
                instance = init();
              }

              return instance;
            }

          }; // end of return

         })(); // end of  mySingleton

        // use like this:
        var data1 = mySingleton.getInstance().getRandomNumber();
        var data2 = mySingleton.getInstance().getRandomNumber();
```