Intro Tutorial Set – ASP.NET MVC
Welcome to ASP.NET with an MVC twist!

You will be building a Book Recommender App, in stages. This material takes a while to get used to, and 
there is a lot of vocabulary to grapple with. Don’t worry, by the time you are done with tasks 1 through 6 
you will have a level of familiarity with the concepts and the vocabulary, and you build on this with each 
project you create. As always, practice builds confidence and makes your coding more fluid.

# Task #1 : See what the Framework looks like and know you can change it
<ul>
<li> Open Visual Studio Code
<li> Create a new project
<li> Select the ASP.NET Web Application (.NET framework)
<li> Call your Project BooksRecommender (you will see that Solution has the same name), and click 
Create
<li> Now select the MVC template, and change in the top right hand corner to add some 
authentication, and then click Create
<li> View the folders in Solution Explorer. Open them up if you don’t remember what they store.
<li> Now run the project, click the IIS Express link
<li> This is the standard material, doesn’t look like a BookReccommender, so 
<ul>
      <li> Open the Views folder, and then the Home folder
      <li> See the .cshtlm files? What do you think .cshtml stands for?
      <li> Open index.cshtml (this is the one for that first page, you’ll see) 
</ul>
<li> change the level one heading title in the jumbotron, change the paragraph in the jumbotron, change the level 2 heading tag, make a 
couple of simple changes
<li> Run the project again, this times you should see the changes.
<li> Click the About tab. Not very Book Recommender’ish. 
<ul>
       <li> Open About.cshtml in the Home folder under Views. What do you think ViewBag is?
       <li> In the paragraph tag, add something like “This app is about books and how to put them out there.”
       <li> Notice the ViewBag.Title and ViewBag.Message. Let’s find out where these are set in the first place.
       <li> Look up at the top of About.cshtml, see the @{ ViewBag.title …}? Set this to “Books To Remember”.
       <li> Expand the Controllers folder, and open HomeController.cs.
       <li> Find the method called About, that returns an ActionResult – notice what’s in here? Change the Message to “Book Recommender”.
       <li> Expand the Shared folder and open the _Layout.cshtml file. See what’s in the <footer> tag ? Change this to “@DateTime.Now.Year Edition BookRecommender.
       <li> Run the project and see the changes

<li> Change the application name in Views\Shared\_Layout.cshtml. Look for Application name, and 
change this to Books Recommender. Run the project again and see the change in the top left 
corner.
</ul>
Cosmetics Over! Now for the real stuff! BTW, next class, we add a couple of images and jazz this up…

# Task #2: Setup the model, to map to the database … everyone knows you have to have a database
<ul>
<li> Now right click on the Models folder(it’s empy initially) and choose add class
<li> Call it Book.cs (what does cs stand for?)
<li> Add attributes to the Book class, using prop tab tab(try it, it’s a shortcut) and then changing to 
reflect the following:

<br>
public class Book<br>
&nbsp; {<br>
&nbsp; &nbsp;  public int ID { get; set; }<br>
&nbsp; &nbsp;  public string Title { get; set; }<br>
&nbsp; &nbsp;  public string Author { get; set; }<br>
&nbsp; &nbsp;  public string Description { get; set; }<br>
&nbsp;  }<br>
<br>
    <li> Make sure there is an attribute int ID, and make sure it’s spelt ID. (Cos otherwise the DB powers will bite later on)
    <li> Can you guess what set and get do?

<li> Now add the database context. Ok, you can cheat for this one.
<pre>
 public class BooksRecommenderDbContext : DbContext {
 }
</pre>
    <li> The DbContext bit may have a red squiggly underneath, which you can fix with Visual Studio’s help – use alt and enter, or ctrl and dot, and select the ‘Install Entity 
Framework’ or ‘Using entity framework’, whichever comes up. 
    <li> Do you know what entity framework is?
    <li> Now give this class an attribute, a fillable collection of objects from the database
<pre>
namespace BooksRecommender.Models
{
 public class Book
 {
 public int ID { get; set; }
 public string Title { get; set; }
 public string Author { get; set; }
 public string Description { get; set; }
 }
 public class BooksRecommenderDbContext : DbContext {
 public DbSet&lt;Book&gt; Books { get; set; }
 }
}
</pre>
<li> The problem now is that we need to let the database know what its going to use to 
deliver the objects (the books)
<li> Find a file called web.config at the end of solution explorer. Open this and look 
for a string DefaultConnection
 <connectionStrings>
 <add name="DefaultConnection" connectionString="Data 
Source=(LocalDb)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\aspnet-BookRecommender20210427071119.mdf;Initial Catalog=aspnet-BookRecommender-20210427071119;Integrated 
Security=True"
- providerName="System.Data.SqlClient" />
Change to the customized connection string. What’s a DB connection String?
 <connectionStrings>
 <add name="BooksRecommenderDbContext" connectionString="Data 
Source=(LocalDb)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\aspnet-BookRecommender20210427071119.mdf;Initial Catalog=aspnet-BookRecommender-20210427071119;Integrated 
Security=True"
 providerName="System.Data.SqlClient" />
 </connectionStrings>
</ul>
OK, got the cosmetic stuff done, got the basis for the DB set up, moving on …


# Task #3: The Controller, the logic for joining the data with the page the user sees
<ul>
<li> Right click on the Controllers folder, and add a controller called BooksRecommenderController. 
Take the MVC 5 Controller Empty option.
<ul>
    <li>You should see a file called BooksRecommenderController.cs in the Controllers folder
    <li>You should also glance at the Views folder and see that there is a new folder called 
</ul>
BooksRecommender
<li> Check the Views folder, you should see a new folder called Books, currently empty.
<li> Now run the app and type in BooksRecommender after the stuff in the URL – it should result in 
Server Error!!
<li> Why? Because there is no user interface part, no view!
<li> Right click on the BooksRecommender Views folder and add a View, call the View Index (why? 
Do you know the name of any landing page?) and take the empty template
<li> Now run the app again and this time after you add BooksRecommender, you should see a view
<li> Now let’s add the details for all Books objects
 We use some Razor syntax to bring in the type of data
<pre>
 @model IEnumerable&lt;BooksRecommender.Models.Book&gt;
</pre>
<li> Add a link to create Book objects. Can you guess what an ActionLink is?
<p>
 @Html.ActionLink("Create New", "Create")
 </p>
<li> Run the project and click the Create link

 Now what happens when we go to the Create page? Not found!
<li> We have to modify this by adding a new view and a controller for that view, just as was required 
for the Index view (home view, landing page)
<li> Ok, now let’s add some additional actions to take on the items in the list of Books
<p>Helper methods DisplayNameFor and DisplayFor embed the title of the attribute and the value of the attribute respectively. The model is the data passed in to the view.</p>
<p>To turn this into the standard CRUD project, we add the 'Edit, Details and Delete', we already have the Create. Notice that an item id is being passed to these operations.</p>
<pre>
&lt;h2&gt;Books&lt;/h2&gt;
&lt;table&gt;
 &lt;thead&gt;@Html.DisplayNameFor(model => model.Title)&lt;/thead&gt;
 &lt;thead&gt;@Html.DisplayNameFor(model => model.Author)&lt;/thead&gt;
 &lt;thead&gt;@Html.DisplayNameFor(model=>model.Description)&lt;/thead&gt;
 @foreach (var item in Model)
 {
 &lt;tr&gt;
 &lt;td&gt;
 @Html.DisplayFor(modelItem => item.Title)
 &lt;/td&gt;
 &lt;td&gt;
 @Html.DisplayFor(modelItem => item.Author)
 &lt;/td&gt;
 &lt;td&gt;
 @Html.DisplayFor(modelItem => item.Description)
 &lt;/td&gt;
 &lt;td&gt;
 @Html.ActionLink("Edit", "Edit", new { id = item.ID }) |
 @Html.ActionLink("Details", "Details", new { id = item.ID }) |
 @Html.ActionLink("Delete", "Delete", new { id = item.ID }) |
 &lt;/td&gt;
 
 &lt;/tr&gt;
 }
 &lt;/table&gt;
</pre>
<li> Now when we run this we get a null pointer exception because the list of Books is not there yet
<li> We need to modify the controller to return a list of Book objects.
<li> Add an attribute above the Index method, and pass this into the View for Index.
<br>
&nbsp; namespace BookRecommender.Controllers<br>
&nbsp; {<br>
&nbsp; public class BooksRecommenderController : Controller<br>
&nbsp; {<br>
&nbsp;&nbsp; private BooksRecommenderDbContext _db = new BooksRecommenderDbContext();<br>
&nbsp;&nbsp; // GET: BooksRecommender<br>
&nbsp;&nbsp; public ActionResult Index()<br>
&nbsp;&nbsp; {<br>
&nbsp;&nbsp;&nbsp; return View(_db.Books.ToList());<br>
&nbsp;&nbsp;&nbsp; }<br>

<br>
&nbsp;&nbsp; }<br>
&nbsp; }<br>
You may have to bring in the BooksRecommenderDbContext, use Alt & Enter or Ctrl and dot and choose 
the appropriate Using. What does Using do?

<li> Now run the project again and this time there should not be a problem.
</ul>

# Task #4 : The Create View & Controller

Now add the Create view and the Create controller methods.
<ul>
<li> Start with the create view, to accept values and to save values.
<li> This means we need a GET Controller method and a Post controller method, and a user View 
page for creating a new Book recommendation.
<li> Open the BooksRecommenderController.cs file and add a GET controller for the create View.
<li> Start with the View for Create : Expand the BooksRecommender folder under Views. You can 
see the index.cshtml file. Right click on the BooksRecommender folder and add a new View. 
Give the View name a name of Create, and this time choose a Create template and a Model 
class to match the Book class. This should be BookRecommeder.Models.Book. What do you see 
when you open this up?
 What’s Html.ValidationSummary?
- What’s Html.EditorFor
<li> Go the controller, BooksRecommenderController.cs, and add a new method that returns the 
View for Create.
<pre>
// GET: Restaurant/Create
 public ActionResult Create()
 {
 return View();
 }
</pre>
<li> How do we get the stuff entered to be added as a database entry? We do a POST, with the data. 
What’s a POST?
<p>
Now we want to save the content when an item is added, so we need a POST request
<pre>
[HttpPost]
 [ValidateAntiForgeryToken]
 public ActionResult Create(Book book) {
 if (ModelState.IsValid) {
 _db.Books.Add(book);
 _db.SaveChanges();
 return (RedirectToAction("Index"));
 }
 return View();
 }
</pre>
</p>
<li> Run the project, go to Create and add a book recommendation
</ul>

# Task #5: Buttons and Links!
<ul>
<li> Let’s make the buttons on the landing page go to parts of the application
<li> Open the index.cshtml in the Home Views folder.
<li> We want the button in the jumbotron to go to the home view for the books, so replace this:
<pre>
&lt;a href="https://asp.net" class="btn btn-primary btn-lg"&gt;Learn more &raquo;&lt;/a&gt;
</pre>
With
<pre>
&lt;a class="btn btn-default"
 @Html.ActionLink("See The Books", "Index", "BooksRecommender")&gt;&raquo;&lt;/a&gt;
</pre>
<li> Now make the ‘Learn More’ in the first column redirect to the Create View
<li> Swap out 
<pre>
&lt;a class="btn btn-default"
- href="https://go.microsoft.com/fwlink/?LinkId=301865"&gt;Learn more 
&raquo;&lt;/a&gt;</p>
</pre>
and replace with 
<pre>

        <p>@Html.ActionLink("See The Books", "Index", "Books", null, new { @class = "btn btn-primary"})</p>
</pre>
What do you think this does?
</ul>

<h1>Task #6 : Over To You! Finish Off The Details, Edit and Delete</h1>
<ul>
<li>Add a view for details, by choosing the Model
<li>Add controllers for details:
<pre>
 // Get only here
 public ActionResult Details(int? id)
 {
 if (id == null)
 {
 return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
 }
 Book book = _db.Books.Find(id);
 if (book == null) {
 return HttpNotFound();
 }
 return View(book);
 }
</pre>
<li>Add a view for Edit by choosing the model, and this time we need 2 controller methods, 
one for Get the other for POST.
<pre>
 // Get here
 public ActionResult Edit(int? id)
 {
 if (id == null)
 {
 return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
 }
 Book book = _db.Books.Find(id);
 if (book == null)
 {
 return HttpNotFound();
 }
 return View(book);
 }
</pre>
<pre>
 // Post here
 [HttpPost]
 [ValidateAntiForgeryToken]
 public ActionResult Edit(Book book)
 {
 if (ModelState.IsValid)
 {
 _db.Entry(book).State = System.Data.Entity.EntityState.Modified;
 _db.SaveChanges();
 return RedirectToAction("Index");
 }
 return View(book);
 }
</pre>
<li>Add a delete View, and a Get and a POST method for delete in the controller.
<pre>
// Get here
 public ActionResult Delete(int? id)
 {
 if (id == null)
 {
 return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
 }
 Book book = _db.Books.Find(id);
 if (book == null)
 {
 return HttpNotFound();
 }
 return View(book);
 }
 // POST here
 [HttpPost, ActionName("Delete")]
 [ValidateAntiForgeryToken]
 public ActionResult Delete(int id)
 {
 Book book = _db.Books.Find(id);
 if (book == null)
 {
 return HttpNotFound();
 }
 _db.Books.Remove(book);
 _db.SaveChanges();
 return RedirectToAction("Index");
 }
</pre>
</ul>

Congratulations on building your ASP.NET MVC Solution!

<p>
Note:
<ul>
<li>For links:
@Html.ActionLink("The text", "Index", "The name of the controller")
<li>For Button Links, pass in the button class as an instance:
 @Html.ActionLink("Check Things",
 "Index", "Name of the controller",
null,
new { @class = "btn btn-primary btn-large" })
</ul>