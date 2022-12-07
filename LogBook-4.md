# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

* Scaffolding is a code generation Framework
* It is developed by Microsoft  to perform CRUD(Create, Retrieve,Update and Delete) operations for us.
* Scaffolding engine uses Microsoft’s T4 templates to generate basic controllers and views for the models
* Scaffolding blends with Entity Framework and creates the instance for the mapped entity model and generates code of all CRUD Operations

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)   
[INSERT LINKT TO YOUR CODE REPOSITORY HERE](https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath)

### Screen Shots :

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/Student_list.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/Validation.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentDetails.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentEdit.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentDelete.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentDelete.jpg" width= "800"/>

<img src="" width= "800"/>
  
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[INSERT LINKT TO YOUR CODE REPOSITORY HERE](https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath) 

### Screen Shots

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/StudentLists.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/StudentDetails.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/StudentEdit.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/StudentDelete.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_MVC_Contoso-Sudath/blob/master/Screen_Shots/StudentAdd.jpg" width= "800"/>

<img src="" width= "800"/>


## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Mass assignment, also known as over-posting, is an attack used on websites that involve some sort of model-binding to a request. It is used to set values on the server that a developer did not expect to be set.

The Binding class is used to bind a property of a control with the property of an object. For creating a Binding object, the developer must specify the property of the control, the data source, and the table field to which the given property will be bound.

## Task 4 (20 marks) – Sort and Filter

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[Part 2, MVC Contoso]()

[INSERT LINKT TO YOUR CODE REPOSITORY HERE](https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath)

### Screen Shots:

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentSorting.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/Validation.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentSortingF.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentSearching.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentPaging.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/StudentStatistics.jpg" width= "800"/>

<img src="" width= "800"/>


## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

### Screen Shots:

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/DataMigration.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/DropDatabase1.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/InitialCreate.jpg" width= "800"/>

<img src="https://github.com/BNU-CO550-Web-Application/ASP_RazorContoso-Sudath/blob/master/Screen_Shot/UpdateDatabase.jpg" width= "800"/>

<img src="" width= "800"/>


[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach

