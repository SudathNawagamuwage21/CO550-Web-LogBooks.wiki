# CO550 LogBook 3 (20%)

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 6.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-6.0)     

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

[A link to LogBook 3 Github Code Here](https://github.com/BNU-CO550-Web-Application/ASP-Razor-Shoes-Sudath)

### Screen Shots

<img src="https://github.com/BNU-CO550-Web-Application/ASP-Razor-Shoes-Sudath/blob/master/ScreenShots/Screenshot1.jpg" width ="800" />

<img src="https://github.com/BNU-CO550-Web-Application/ASP-Razor-Shoes-Sudath/blob/master/ScreenShots/Screenshot2.jpg" width= "800" />

<img src="https://github.com/BNU-CO550-Web-Application/ASP-Razor-Shoes-Sudath/blob/master/ScreenShots/Screenshot3.jpg" width= "800" />

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 6.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)     

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

[A link to LogBook 3 Github Code Here](https://github.com/BNU-CO550-Web-Application/ASP-MVC-Shoes-Sudath/tree/master/ASP-MVC-Shoes)

### Screen Shots

<img src="https://github.com/BNU-CO550-Web-Application/ASP-MVC-Shoes-Sudath/blob/master/ASP-MVC-Shoes/ScreenShots/Screenshot1.jpg" width ="800" />

<img src="https://github.com/BNU-CO550-Web-Application/ASP-MVC-Shoes-Sudath/blob/master/ASP-MVC-Shoes/ScreenShots/Screenshot2.jpg" width= "800" />

<img src="https://github.com/BNU-CO550-Web-Application/ASP-MVC-Shoes-Sudath/blob/master/ASP-MVC-Shoes/ScreenShots/Screenshot3.jpg" width= "800" />

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

[ASP.NET Core 6.0 Razor Pages Contoso Tutorial ](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-6.0&tabs=visual-studio)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[A link to LogBook 3 Github Code Here](https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath)

### Screen Shots

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/Student_list.jpg" width ="800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/Scapfolding.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/Student_Cs.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/DbInitialsation_Cs.jpg" width= "800"/>

<img src="" width= "800"/>

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

[ASP.NET Core 6.0 MVC Contoso Tutorial](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-6.0)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[A link to LogBook 3 Github Code Here](https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath)

### Screen Shots

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/StudentLists.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/Scapfolding.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/Student_Cs.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/Student_Cs.jpg" width ="800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/DbIntialsation.jpg" width= "800"/>

<img src="" width= "800"/>



## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

[**_The Entity Framework enables developers to work with data in the form of domain-specific objects and properties, such as customers and customer addresses, without having to concern themselves with the underlying database tables and columns where this data is stored._**]

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 

- Database First

If you have already a designed database and you don’t want to do extra effort then you can go with this approach. If your database is ready then Entity Framework will complete his duty and create POCO entities for you with T4 template. You can modify the database manually and update model from database. So, we can say, entity framework is able to create your model classes based on tables and columns from relational database. Database => Model => Code 
- Model First

In this approach, you need to draw your model first and let workflow to decide to generate your database. If you are going to work with small project then it will be best. You cannot make manual change into database because of you don’t have command on database, but you can made the changes into model classes.So, using the entity framework designer, you can create your model classes and based on your model classes. Model => Code => Database 

- Code First
It is very popular approach between MVC programmers. It has full control over the code rather than database activity. Using this approach we can do all the database activity from the code. So, we can say manual changes to database have been lost to use this and everything is depended on the code.In this you need to create POCO entities as data model. Code => Databse

(Reference: https://www.c-sharpcorner.com/blogs/code-first-vs-database-first-vs-model-first-approach1)

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

**_Razor page are useing Model First_**