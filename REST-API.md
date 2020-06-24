# Endpoints

All api endpoints can be reached from ```http://{deployment-url}/api/```

## Authentication, user endpoints

### SIGN UP

POST ```/signup``` 

Example data: 

{
	"email":"orkunmuti@gmail.com",
	"password":"123123",
	"name":"Orkun",
	"surname":"Muti",
	"foodProvider":true}

### SIGN IN

POST ```/signin```

### GET USER DETAILS

You must be signed in to use this endpoint

GET ```/users/:id```

### UPDATE USER

You must be signed in to use this endpoint

POST ```/users/:id```

Example data:

{"user":{"name":"Orkun","surname":"Muti","city":"İstanbul","state":"Kadıköy","image":"3983f367-461b-40a1-a310-0c0c8828feda.png","userAllergy":["pork","banana","meat"]}}

## Recipe endpoints

Example data:

You have to be signed in to use these endpoints, because these endpoints require JWT authentication to block spamming of the USDA Api and make sure user is authenticated to do something with the recipes.

### CREATE RECIPE
POST ```/recipes```

{"recipe":{"createdBy":35,"image":"data:image/jpeg;base64,","title":"Best pizza ever","description":"The pizza you ever dreamt of. Just wow man.","directions":"<ul>\n  <li>Prepare the dough</li>\n  <li>Put the ingredients</li>\n  <li>Bake it</li>\n  <li>You are done.</li>\n</ul>","ingredients":[{"id":169081,"description":"Cheese spread, cream cheese base","foodPortions":[{"value":28.35,"label":"undetermined oz 28.35 g","id":169081},{"value":240,"label":"undetermined cup 240 g","id":169081},{"value":100,"label":"100 g","id":169081}],"portion":1,"unitValue":100,"unitLabel":"100 g"},{"id":174584,"description":"Sausage, smoked link sausage, pork","foodPortions":[{"value":68,"label":"undetermined link (4\" long x 1-1/8\" dia) 68 g","id":174584},{"value":16,"label":"undetermined link, little (2\" long x 3/4\" dia) 16 g","id":174584},{"value":100,"label":"100 g","id":174584}],"portion":"0.2","unitValue":68,"unitLabel":"undetermined link (4\" long x 1-1/8\" dia) 68 g"},{"id":170501,"description":"Tomatoes, crushed, canned","foodPortions":[{"value":121,"label":"undetermined cup 121 g","id":170501},{"value":100,"label":"100 g","id":170501}],"portion":1,"unitValue":100,"unitLabel":"100 g"}],"servingSize":"2","timeToMake":"45","difficulty":"Easy","creatorName":"Orkun Muti"}}

### UPDATE RECIPE
PUT ```/recipes/:id```

Example data:

{"createdBy":35,"image":"87a476a9-7e07-49aa-9d23-baf527214564.png","title":"Churros","description":"These Mexican fritters are very common at fairs. In my border hometown, the line at this stand is always overwhelming. People wait hours in line just to get a taste of these churros. I have run across several recipes but this is the best one by far.","directions":"<ul>  <li>In a small saucepan over medium heat, combine water, 2 1/2 tablespoons sugar, salt and 2 tablespoons vegetable oil. Bring to a boil and remove from heat. Stir in flour until mixture forms a ball.</li>  <li>Heat oil for frying in a deep fryer or deep pot to 375 degrees F (190 degrees C). Pipe 5- to 6-inch strips of dough into the hot oil using a sturdy pastry bag fitted with a medium star tip. Do not overcrowd the oil. Fry until golden; drain on paper towels.</li>  <li>Combine 1/2 cup sugar and cinnamon. Roll drained churros in cinnamon and sugar mixture.</li></ul>","ingredients":[{"recipeId":"172","unitValue":237,"unitLabel":"undetermined cup 237 g","description":"Water, bottled, generic","id":"174158","portion":1,"foodPortions":[{"id":"174158","value":29.6,"label":"undetermined fl oz 29.6 g","recipeId":"172"},{"id":"174158","value":237,"label":"undetermined cup 237 g","recipeId":"172"},{"id":"174158","value":1,"label":"undetermined ml 1 g","recipeId":"172"},{"id":"174158","value":100,"label":"100 g","recipeId":"172"}]},{"recipeId":"172","unitValue":3,"unitLabel":"undetermined tsp unpacked 3 g","description":"Sugars, brown","id":"168833","portion":2,"foodPortions":[{"id":"168833","value":3,"label":"undetermined tsp unpacked 3 g","recipeId":"172"},{"id":"168833","value":220,"label":"undetermined cup packed 220 g","recipeId":"172"},{"id":"168833","value":145,"label":"undetermined cup unpacked 145 g","recipeId":"172"},{"id":"168833","value":4.6,"label":"undetermined tsp packed 4.6 g","recipeId":"172"},{"id":"168833","value":3.2,"label":"undetermined tsp brownulated 3.2 g","recipeId":"172"},{"id":"168833","value":100,"label":"100 g","recipeId":"172"}]},{"recipeId":"172","unitValue":13.6,"unitLabel":"undetermined tablespoon 13.6 g","description":"Vegetable oil, palm kernel","id":"171422","portion":2,"foodPortions":[{"id":"171422","value":13.6,"label":"undetermined tablespoon 13.6 g","recipeId":"172"},{"id":"171422","value":218,"label":"undetermined cup 218 g","recipeId":"172"},{"id":"171422","value":27,"label":"undetermined tbsp (1/8 cup) 27 g","recipeId":"172"},{"id":"171422","value":100,"label":"100 g","recipeId":"172"}]},{"recipeId":"172","unitValue":158,"unitLabel":"undetermined cup 158 g","description":"Rice flour, white, unenriched","id":"169714","portion":1,"foodPortions":[{"id":"169714","value":158,"label":"undetermined cup 158 g","recipeId":"172"},{"id":"169714","value":100,"label":"100 g","recipeId":"172"}]},{"recipeId":"172","unitValue":100,"unitLabel":"100 g","description":"Oil, canola","id":"172336","portion":1,"foodPortions":[{"id":"172336","value":14,"label":"undetermined tbsp 14 g","recipeId":"172"},{"id":"172336","value":218,"label":"undetermined cup 218 g","recipeId":"172"},{"id":"172336","value":4.5,"label":"undetermined tsp 4.5 g","recipeId":"172"},{"id":"172336","value":100,"label":"100 g","recipeId":"172"}]},{"recipeId":"172","unitValue":120,"unitLabel":"undetermined cup unsifted 120 g","description":"Sugars, powdered","id":"169656","portion":0.5,"foodPortions":[{"id":"169656","value":120,"label":"undetermined cup unsifted 120 g","recipeId":"172"},{"id":"169656","value":100,"label":"undetermined cup sifted 100 g","recipeId":"172"},{"id":"169656","value":8,"label":"undetermined tbsp unsifted 8 g","recipeId":"172"},{"id":"169656","value":2.5,"label":"undetermined tsp 2.5 g","recipeId":"172"},{"id":"169656","value":100,"label":"100 g","recipeId":"172"}]}],"servingSize":"4","timeToMake":"20","difficulty":"Easy","creatorName":"Orkun Muti"}

### GET RECIPE
GET ```/recipes/:id```

### GET ALL RECIPES
GET ```/recipes```

### GET INGREDIENT
GET ```/ingredients/:id```

Example data:

id = 513506

### SEARCH INGREDIENT
POST ```/ingredients```

Example data:

{
    "query": {
        "filter": "meat",
        "pageNumber": 1
    }
}

### CALCULATE NUTRIENTS
POST ```/nutrients```

Example data:

{ "objectToSend":{"searchArray":[
    746776,746777], 
    "dataToSend":{"746776":100,"746777":100}
}}

