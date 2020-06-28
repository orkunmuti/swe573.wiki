Welcome to the **SWE 573** wiki! 

[Live demo](http://3.127.248.60/recipes)

[API endpoint](http://3.127.248.60/api/)

[Request example for API](http://3.127.248.60/api/recipes)

This wiki includes the details about the work done throughout the course. You can find the course details [here](https://www.cmpe.boun.edu.tr/tr/courses/swe573).

You can see the detailed work on the assignments from the links given below:

## Assignment List

- [x] [Assignment 0](https://github.com/mutisama/swe573/wiki/Assignment-0)
- [x] [Assignment 1](https://github.com/mutisama/swe573/wiki/Assignment-1)
- [x] [Assignment 2](https://github.com/mutisama/swe573/wiki/Assignment-2)
- [x] [Assignment 3](https://github.com/mutisama/swe573/wiki/Assignment-3)

The [research section](https://github.com/mutisama/swe573/wiki/research) includes the research work.

## Project management

Project management chart with timeline can be found in [Gant Chart](https://github.com/mutisama/swe573/blob/master/ChewyGant.pdf)

The source files to the application can be found here in [back-end](https://github.com/mutisama/swe573/tree/master/back-end).

[Back-end](https://github.com/mutisama/swe573/tree/master/back-end) also includes front-end section in [public folder](https://github.com/mutisama/swe573/tree/master/back-end/src/public)

## Requirements and Q&A

[Requirements](https://github.com/mutisama/swe573/wiki/Project-1-:-Requirements)

[Q&A](https://github.com/mutisama/swe573/wiki/Project-1-:-Q-&-A)

## UML diagram and user scenario

[Class diagram](https://github.com/mutisama/swe573/wiki/Project-1:-Class-Diagram)

[Use case diagrams](https://github.com/mutisama/swe573/wiki/Project-1:-Use-Case-Diagram)

[Sequence diagrams](https://github.com/mutisama/swe573/wiki/Project-1:-Sequence-Diagram)

[User scenarios](https://github.com/mutisama/swe573/wiki/Project-1:-Scenarios-and-Mockups)

## Using App

### Tech Stack

Back-end : NodeJS + Express
Front-end : React
Database: PostgreSQL
Deployment: AWS Ubuntu machine

In order to start using the application:
- Install postgresql, create a empty database called ```foodstore```

- ```psql -U postgres foodstore < backup.sql``` to create necessary tables in your database

- cd to ```backend``` folder, create your ```.env``` file for necessary parameters, the structure to the .env file can be found here.

- ```git clone https://github.com/mutisama/swe573.git```

- cd to ```backend/src/public``` folder, run ``` npm install && npm run build```

- cd back to ```backend``` and ```npm install && npm start```

## Nutrition Calculation

[The related code to the nutrition calculation for back-end](https://github.com/mutisama/swe573/blob/master/back-end/src/api/controllers/recipeController.js)

## REST API

From the related [endpoint](http://3.127.248.60/api/), you are able to trigger various functions. For example: Get Recipes, Calculate nutrients, Update user profile etc. The documentation for the endpoint is in the [REST API](https://github.com/mutisama/swe573/wiki/REST-API) section of wiki.

## Tests

Application passes all the test written, these are in the [Test Cases](https://github.com/mutisama/swe573/wiki/Test-Cases) of wiki

## Deployment

Application is deployed on a AWS EC2 Ubuntu machine, can be reached from ```http://3.127.248.60```