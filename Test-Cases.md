| Test Case ID 	| Test scenario       	| Test steps                            	| Test data 	| Expected results                            	| Pass/Fail 	|
|--------------	|---------------------	|---------------------------------------	|-----------	|---------------------------------------------	|-----------	|
| 1            	| get all the recipes 	| get all recipes and  send as an array 	| none      	| status = 200 && respond.body = typeof array 	| Pass      	|


| Test Case ID 	| Test scenario      	| Test steps                                 	| Test data           	| Expected results                                                                                                                                                                                                       	| Pass/Fail 	|
|--------------	|--------------------	|--------------------------------------------	|---------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------	|
| 2            	| Get a recipe by id 	| Get the recipe by id and send as an object 	| req.params.id = 169 	| status = 200 && respond.body = typeof object &&  response.body.should.have.property('ingredients') &&  response.body.should.have.property('user') && response . body . should . have . property ( 'id' ). eq ( '169' ) 	| Pass      	|


| Test Case ID 	| Test scenario                 	| Test steps                                 	| Test data           	| Expected results                          	| Pass/Fail 	|
|--------------	|-------------------------------	|--------------------------------------------	|---------------------	|-------------------------------------------	|-----------	|
| 3            	| Should not get a recipe by id 	| Get the recipe by id and send as an object 	| req.params.id = 120 	| response . should . have . status ( 400 ) 	| Pass      	|


| Test Case ID 	| Test scenario                                 	| Test steps                                                           	| Test data                                                                                                                                 	| Expected results                                                                                                                                                                        	| Pass/Fail 	|
|--------------	|-----------------------------------------------	|----------------------------------------------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------	|
| 4            	| search for nutrients by filter and pageNumber 	| Search for nutrients by filter and pageNumber, send paginated result 	| req.body  = {          filter :   'meat' ,          pageNumber :   1 ,       } && Authorization :   `Bearer  ${ process . env . MOCK_TOKEN } 	| response . should . have . status ( 200 );            response . body . should . be . a ( 'object' );            response . body . should . have . property ( 'currentPage' ). eq ( 1 ) 	| Pass      	|

| Test Case ID 	| Test scenario              	| Test steps                                       	| Test data              	| Expected results                                                                                                                                                                                                                                                                  	| Pass/Fail 	|
|--------------	|----------------------------	|--------------------------------------------------	|------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------	|
| 5            	| Get nutrient details by id 	| Get nutrient details by id and send as an object 	| req.params.id =513506  	| response . should . have . status ( 200 );            response . body . should . be . a ( 'object' );            response . body . should . have . property ( 'id' ). eq ( 513506 );            response . body . should . have . property ( 'description' ). eq ( 'BEE POLLEN' ) 	| Pass      	|

| Test Case ID 	| Test scenario                           	| Test steps                                                        	| Test data                                                                                                                                                                        	| Expected results                                                                                                                                                                                                                                    	| Pass/Fail 	|
|--------------	|-----------------------------------------	|-------------------------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------	|
| 6            	| Calculate nutrients of ingredient array 	| Calculate nutrients by ingredient id array and return as an array 	| req.body = {          objectToSend :  {            searchArray :  [ 746776 ,  746777 ],            dataToSend :  {  '746776' :   100 ,  '746777' :   100  },         },       }  	| response . should . have . status ( 200 );            expect ( response . body ). to . be . an ( 'array' ). that . deep . includes ({              name :   'Protein' ,              amount :   4.87 ,              unitName :   'G' ,           }) 	| Pass      	|

## Test results

``` Recipes API
    GET /api/recipes
      ✓ It should get all the recipes (46ms)
    GET /api/recipes/:id
      ✓ It should get a recipe by id
      ✓ It should not get a recipe by id
    POST /api/ingredients
query { filter: 'meat', pageNumber: 1 }
      ✓ It should search for nutrients by filter and pageNumber (1232ms)
    POST /api/ingredients/:id
      ✓ It should get nutrient details by id (566ms)
    POST /api/nutrients
      ✓ It should calculate nutrients by ingredient id array (719ms)


  6 passing (3s) ```