# Endpoints

All api endpoints can be reached from ```http://{deployment-url}/api/```

## Authentication, user endpoints

### SIGN UP

POST ```/signup``` 

### SIGN IN

POST ```/signin```

### GET USER DETAILS

GET ```/users/:id, authenticateToken, getUser);```

### UPDATE USER

POST ```/users/:id```

## Recipe endpoints

### CREATE RECIPE

POST ```/recipes```

### UPDATE RECIPE
PUT ```/recipes/:id```

### GET RECIPE
GET ```/recipes/:id```

### GET ALL RECIPES
GET ```/recipes```

### GET INGREDIENT
GET ```/ingredients/:id```

### SEARCH INGREDIENT
POST ```/ingredients```

### CALCULATE NUTRIENTS
POST ```/nutrients```

