<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <table>
        <tr>
            <td>MVC – Model View Controller</td>
            <td>software design pattern used for developing user interfaces that divides the program logic into three interconnected elements. This is done to separate internal representations of information into 1) the way the data is described (Model), 2) what the user sees, 3)how the views and the data are coordinated</td>
        </tr>
        <tr>
            <td>Solution explorer</td>
            <td>Special window (tool) that supports management of files and folder in your project</td>
        </tr>
        <tr>
            <td>Solution</td>
            <td>A project is contained within a solution, it’s a container for one or more related projects</td>
        </tr>
        <tr>
            <td>Namespace</td>
            <td>Component part in a larger project, brought in by the using directive</td>
        </tr>
        <tr>
            <td>Project</td>
            <td>All the files compiled into an executable, library or website</td>
        </tr>
        <tr>
            <td>Http Attribute, [HttpPost], [HttpGet]</td>
            <td>Attributes preceed controller to distinguish get and post methods of the same name</td>
        </tr>
        <tr>
            <td>.cshtml file extension</td>
            <td>A CSHTML file is a C# HTML webpage file used by Razor, an ASP.NET view engine used to generate webpages </td>
        </tr>
        <tr>
            <td>Index.cshtml</td>
            <td>Default landing page for a View </td>
        </tr>
        <tr>
            <td>ViewBag</td>
            <td>Dynamic type property of controller, used to transfer data from controller to view</td>
        </tr>
        <tr>
            <td>ActionResult</td>
            <td>An ActionResult is a return type of controller methods returning models to views. </td>
        </tr>
        <tr>
            <td>.cs file extension</td>
            <td>C# in here!</td>
        </tr>
        <tr>
            <td>Shared Folder</td>
            <td>Contains all the files used across the application</td>
        </tr>
        <tr>
            <td>Models Folder</td>
            <td>Contains the .cs files that reflect the columns in a database table</td>
        </tr>
        <tr>
            <td>View Folder</td>
            <td>Contains the .cshtml files, used to render the page the user sees</td>
        </tr>
        <tr>
            <td>Controller Folder</td>
            <td>Contains the ‘traffic cop’ logic, .cs files</td>
        </tr>
        <tr>
            <td>Database</td>
            <td>Supports storing and retrieving data </td>
        </tr>
        <tr>
            <td>DB Connection String</td>
            <td>A token to communicate with the database. Configured in web.config.</td>
        </tr>
        <tr>
            <td>Entity Framework</td>
            <td>.NET Framework data-access technology. Uses a code-first technique to write model objects in C# and then the database is automatically created from these classes. Convenient!</td>
        </tr>
        <tr>
            <td>Razor</td>
            <td>markup syntax that lets you embed server-based code (Visual Basic and C#) into web pages</td>
        </tr>
        <tr>
            <td>HTML Helper Methods</td>
            <td>Razor methods that embed HTML in the View</td>
        </tr>
        <tr>
            <td>ActionLink, @Html.ActionLink</td>
            <td>One of a series of HTML ‘Helper’ methods. Inserts a hyperlink into the web page, <a href=”..” …</td>
        </tr>
        <tr>
            <td>@model…</td>
            <td>Directive, specifies type of model passed to a view or page</td>
        </tr>
        <tr>
            <td>displayNameFor, @Html.DisplayNameFor</td>
            <td>Html helper method, embeds the field title</td>
        </tr>
        <tr>
            <td>displayFor, @Html.DisplayFor</td>
            <td>Html helper method, embeds the field value</td>
        </tr>
        <tr>
            <td>Using ...</td>
            <td>Pulls in a namespace</td>
        </tr>
        <tr>
            <td>HTTP</td>
            <td>Protocol to send and receive data between client and server</td>
        </tr>
        <tr>
            <td>HttpPost and HttpGet attributes
                [HttpPost], [HttpGet]
                </td>
            <td>Get is the default.
                Using these attributes resolves which method is called depending on the post or get action (like get for the delete or post for the delete)
                </td>
        </tr>
        <tr>
            <td>HttpStatusCodeResult</td>
            <td>Returns an ActionResultwith specific HTTP response status code and description</td>
        </tr>
        <tr>
            <td>HttpNotFound()</td>
            <td>Returns object made from HttpNotFound class, which means no access possible to this route</td>
        </tr>
      
    </table>
</body>
</html>