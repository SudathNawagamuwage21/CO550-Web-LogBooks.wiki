# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
## 1. What is it?

_**Git is a version control system used for following changes in computer files. It is generally used for source code management in software development. It allows multiple developers to work together.**_

## 2. What is commit, push and pull

_**Git commits means are created with the git commit command to capture the state of a project at that point in time.**_
_**Git push means you are returning the repository after modifying it.**_
_**Git pull means you are fetching the last modified repository.**_


## 3. What is clone

**_Git clone means you are making a copy of the repository in your system._**

## 4. What is branching

**_Branch in Git is used to keep your changes until they are ready. You can do your work on a branch while the main branch (master) remains stable. After you are done with your work, you can merge it with the main office._**

## 5. What is a pull request

**_Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch._**

## 6. What is an Issue

**_An Issue is a note on a repository about something that needs attention. It could be a bug, a feature request, a question or lots of other things.Duplicating an issue is slower for both parties so search through open and closed issues to see if what you’re running into has been addressed already._**

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

**_Minification is the process of minimizing code and markup in your web pages and script files. It’s one of the main methods used to reduce load times and bandwidth usage on websites. Minification dramatically improves site speed and accessibility, directly translating into a better user experience. It’s also beneficial to users accessing your website through a limited data plan and who would like to save on their bandwidth usage while surfing the web._**

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

**_Bootstrap is a free, open-source front-end development framework for the creation of websites and web apps. Designed to enable responsive development of mobile-first websites, Bootstrap provides a collection of syntax for template designs._**

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

**_The SignInManager.SignInAsync method generates a [ClaimsIdentity](https://msdn.microsoft.com/library/system.security.claims.claimsidentity.aspx). Since ASP.NET Identity and OWIN Cookie Authentication are claims-based system, the framework requires the app to generate a ClaimsIdentity for the user._**

* **_ [Microsoft.AspNet.Identity.EntityFramework](http://www.nuget.org/packages/Microsoft.AspNet.Identity.EntityFramework/)_**
**_This package has the Entity Framework implementation of ASP.NET Identity which will persist the ASP.NET Identity data and schema to SQL Server._**

**_* [Microsoft.AspNet.Identity.Core](http://www.nuget.org/packages/Microsoft.AspNet.Identity.Core/)_**
**_* This package has the core interfaces for ASP.NET Identity. This package can be used to write an implementation for ASP.NET Identity that targets different persistence stores such as Azure Table Storage, NoSQL databases etc._**

**_* [Microsoft.AspNet.Identity.OWIN](http://www.nuget.org/packages/Microsoft.AspNet.Identity.Owin/)_**
**_* This package contains functionality that is used to plug in OWIN authentication with ASP.NET Identity in ASP.NET applications. This is used when you add sign in functionality to your application and call into OWIN Cookie Authentication middleware to generate a cookie._**

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

**_You are creating a nullable integer - one which can contain the same range of values, but can also contain null._**

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

## 1. MVC design pattern and the different roles of Models, Views, and Controllers. 

**_MVC is an architectural pattern consisting of three parts: Model, View, Controller. Model: Handles data logic. View: It displays the information from the model to the user. Controller: It controls the data flow into a model object and updates the view whenever data changes._**

## 2. Razor syntax, Using C# mixed with html in your Views/Pages?

**_Razor is a simple programming syntax for embedding server code in web pages._**
**_Razor syntax is based on the ASP.NET framework, the part of the Microsoft.NET Framework that's specifically designed for creating web applications.  _**
**_The Razor syntax gives you all the power of ASP.NET, but is using a simplified syntax that's easier to learn if you're a beginner, and makes you more productive if you're an expert._**
**_Razor web pages can be described as HTML pages with two kinds of content: HTML content and Razor code._**
**_When the server reads the page, it runs the Razor code first, before it sends the HTML page to the browser. The code that is executed on the server can perform tasks that cannot be done in the browser, for example accessing a server database. Server code can create dynamic HTML content on the fly, before it is sent to the browser. Seen from the browser, the HTML generated by server code is no different than static HTML content._**
**_ASP.NET web pages with Razor syntax have the special file extension cshtml (Razor using C#) or vbhtml (Razor using VB)._**


## 3. The MVVM design pattern used by Razor Pages

**_Razor Pages is sometimes described as implementing the MVVM (Model, View ViewModel) pattern. It doesn't. The MVVM pattern is applied to applications where the presentation and model share the same layer. It is popular in WPF, mobile application development, and some JavaScript libraries._**

## 4. Explain Dependancy Injection

**_Dependency injection (DI) is a technique widely used in programming and well suited to Android development. By following the principles of DI, you lay the groundwork for good app architecture._**
**_Implementing dependency injection provides you with the following advantages:_**
**_•	Reusability of code_**
**_•	Ease of refactoring_**
**_•	Ease of testing_**
