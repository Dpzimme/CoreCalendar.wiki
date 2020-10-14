Welcome to the CoreCalendar wiki!

Web based Calendars implemented with various technologies. 

Currently there is a .Net Core implementation, screen shots below. The stack is Core 3.1 Asp.Net MVC / WebAPI on the Back End and Razor / HTML5 / Javascript / CSS on the Front End. The Back End is written in C# using Sql Server, Entity Framework and Linq.
The code demonstrates several Design Patterns, in particular the Strategy and Service Patterns.

The project is a small example of my coding, and could easily be expanded to include a whole list of features such as Stored Procedures, Non clustered Indexes, explicit Repository and Unit of Work Patterns, etc. The database technology could be easily switched to MongoDb or another Document database system to improve performance as the model doesn't require the full Sql Server feature set. The code can be run locally or hosted in Azure App Services / Azure Sql Database / Azure Active Directory.

Future projects will be implemented in some of the Javascript Frameworks, either Angular 10 and / or React. An AWS version is also in the works.

Note this project is missing Azure Credentials as this would be a security breach. If you want to see a working version of this in the cloud, please
feel free to contact me at danzimmerman@sbcglobal.net

Dan Zimmerman
  
Core Calendar screen shots:
    https://github.com/Dpzimme/CoreCalendar/blob/master/CalendarImages1.png
