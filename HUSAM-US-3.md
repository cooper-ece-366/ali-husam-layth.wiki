[Back to requirements...](https://github.com/cooper-ece-366/ali-husam-layth/wiki/Camel)

6 Points: 

Once a user has a list of resources at their disposal, we would like to offer them the ability to save any mosque or restaurant for later! I will set up the framework on the React client side for the user to click buttons and save, delete, and view results they've marked. 

On the server side, I'll use Spring Boot to set up a JPA Repository to communicate with a mysql database (similar to the User repository used for the social login system). I'll create a spring controller that will monitor API Endpoints for any requests or data sent. Spring Boot's JPA framework will allow for an easy and simple CRUD backend to be implemented.

Using mysql, as the social login system also used, I will store the restaurant information as a JSON string for ease of use. I'll clean the data to only store the name, address, rating, and website so that a user can still access relevant information and I can comply with the Google terms of services. 

To receive the data from a POST request, I'll create a POJO to specify the attributes needed and save the result as a string. 