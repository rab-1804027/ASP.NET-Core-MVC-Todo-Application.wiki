<html><head></head><body><h1>ASP.NET Core MVC Project</h1>
<h2>📌 Introduction</h2>
<p>This repository contains a simple <strong>ASP.NET Core MVC</strong> project demonstrating the <strong>Model-View-Controller (MVC)</strong> pattern. It is designed for beginners to understand the basics of building web applications using <strong>ASP.NET Core</strong>.</p>
<h2>🏗 Project Structure</h2>
<p>The project follows the <strong>MVC architecture</strong>, which consists of:</p>
<ul>
<li><strong>Model</strong> - Represents data and business logic.</li>
<li><strong>View</strong> - Handles UI and presentation logic.</li>
<li><strong>Controller</strong> - Manages requests, interacts with the model, and selects views.</li>
</ul>
<h2>🚀 Getting Started</h2>
<h3>1️⃣ Prerequisites</h3>
<p>Ensure you have the following installed:</p>
<ul>
<li><a href="https://dotnet.microsoft.com/en-us/download">.NET SDK</a></li>
<li><a href="https://visualstudio.microsoft.com/">Visual Studio</a> (Recommended) or VS Code</li>
<li>SQL Server (optional, for database integration)</li>
</ul>
<h3>2️⃣ Clone the Repository</h3>
<pre><code class="language-sh">git clone https://github.com/your-username/your-repository.git
cd your-repository
</code></pre>
<h3>3️⃣ Run the Project</h3>
<p>To build and run the project, use:</p>
<pre><code class="language-sh">dotnet run
</code></pre>
<p>Then, open your browser and navigate to:</p>
<pre><code>http://localhost:5000
</code></pre>
<h2>🏗 MVC Structure</h2>
<h3>🟢 <strong>Model (M)</strong></h3>
<ul>
<li>Represents the application's data.</li>
<li>Example:
<pre><code class="language-csharp">public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
</code></pre>
</li>
</ul>
<h3>🔵 <strong>View (V)</strong></h3>
<ul>
<li>Responsible for the UI.</li>
<li>Example:
<pre><code class="language-html">@model Product
&lt;h2&gt;@Model.Name&lt;/h2&gt;
&lt;p&gt;Price: $@Model.Price&lt;/p&gt;
</code></pre>
</li>
</ul>
<h3>🟠 <strong>Controller (C)</strong></h3>
<ul>
<li>Handles user requests and manages interactions.</li>
<li>Example:
<pre><code class="language-csharp">public class ProductController : Controller
{
    public IActionResult Details()
    {
        var product = new Product { Id = 1, Name = "Laptop", Price = 1000 };
        return View(product);
    }
}
</code></pre>
</li>
</ul>
<h2>🔀 Routing in ASP.NET Core MVC</h2>
<h3><strong>What is Routing?</strong></h3>
<p>Routing in ASP.NET Core MVC is the mechanism that maps incoming <strong>HTTP requests</strong> to <strong>controller actions</strong>. It defines how URLs should be structured and how they get processed.</p>
<h3><strong>Types of Routing</strong></h3>
<ol>
<li><strong>Convention-Based Routing</strong> - Defined in <code inline="">Program.cs</code>.</li>
<li><strong>Attribute Routing</strong> - Uses attributes to define routes directly on controllers or actions.</li>
</ol>
<h3><strong>1️⃣ Convention-Based Routing</strong></h3>
<p>Defined inside <code inline="">Program.cs</code>:</p>
<pre><code class="language-csharp">app.UseRouting();
app.UseEndpoints(endpoints =&gt;
{
    endpoints.MapControllerRoute(
        name: "default",
        pattern: "{controller=Home}/{action=Index}/{id?}");
});
</code></pre>
<p>This means:</p>
<ul>
<li>Default controller is <code inline="">HomeController</code>.</li>
<li>Default action is <code inline="">Index()</code>.</li>
<li><code inline="">{id?}</code> is optional.</li>
</ul>
<h3><strong>2️⃣ Attribute Routing</strong></h3>
<p>Allows defining routes directly in controllers:</p>
<pre><code class="language-csharp">[Route("product")]
public class ProductController : Controller
{
    [Route("details/{id}")]
    public IActionResult Details(int id)
    {
        var product = new Product { Id = id, Name = "Laptop", Price = 1000 };
        return View(product);
    }
}
</code></pre>
<p>Now, accessing <code inline="">http://localhost/product/details/1</code> will call <code inline="">Details(1)</code>.</p>
<h2>🔗 Useful Commands</h2>

Command | Description
-- | --
dotnet new mvc | Create a new ASP.NET Core MVC project
dotnet run | Run the project
dotnet build | Build the project
dotnet watch run | Run the project with live reload


<h2>📚 Resources</h2>
<ul>
<li><a href="https://learn.microsoft.com/en-us/aspnet/core/mvc/overview?view=aspnetcore-7.0">ASP.NET Core MVC Documentation</a></li>
<li><a href="https://learn.microsoft.com/en-us/ef/core/">Entity Framework Core</a></li>
<li><a href="https://learn.microsoft.com/en-us/aspnet/core/razor-pages/">Razor Pages Guide</a></li>
<li><a href="https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing">ASP.NET Core Routing</a></li>
</ul>
<h2>📜 License</h2>
<p>This project is licensed under the <strong>MIT License</strong>.</p>
<hr>
<p>🔥 Happy Coding! 🚀</p></body></html># ASP.NET Core MVC Project

## 📌 Introduction
This repository contains a simple **ASP.NET Core MVC** project demonstrating the **Model-View-Controller (MVC)** pattern. It is designed for beginners to understand the basics of building web applications using **ASP.NET Core**.

## 🏗 Project Structure
The project follows the **MVC architecture**, which consists of:

- **Model** - Represents data and business logic.
- **View** - Handles UI and presentation logic.
- **Controller** - Manages requests, interacts with the model, and selects views.

## 🚀 Getting Started

### 1️⃣ Prerequisites
Ensure you have the following installed:
- [[.NET SDK](https://dotnet.microsoft.com/en-us/download)](https://dotnet.microsoft.com/en-us/download)
- [[Visual Studio](https://visualstudio.microsoft.com/)](https://visualstudio.microsoft.com/) (Recommended) or VS Code
- SQL Server (optional, for database integration)

### 2️⃣ Clone the Repository
```sh
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

### 3️⃣ Run the Project
To build and run the project, use:
```sh
dotnet run
```
Then, open your browser and navigate to:
```
http://localhost:5000
```

## 🏗 MVC Structure
### 🟢 **Model (M)**
- Represents the application's data.
- Example:
  ```csharp
  public class Product
  {
      public int Id { get; set; }
      public string Name { get; set; }
      public decimal Price { get; set; }
  }
  ```

### 🔵 **View (V)**
- Responsible for the UI.
- Example:
  ```html
  @model Product
  <h2>@Model.Name</h2>
  <p>Price: $@Model.Price</p>
  ```

### 🟠 **Controller (C)**
- Handles user requests and manages interactions.
- Example:
  ```csharp
  public class ProductController : Controller
  {
      public IActionResult Details()
      {
          var product = new Product { Id = 1, Name = "Laptop", Price = 1000 };
          return View(product);
      }
  }
  ```

## 🔀 Routing in ASP.NET Core MVC
### **What is Routing?**
Routing in ASP.NET Core MVC is the mechanism that maps incoming **HTTP requests** to **controller actions**. It defines how URLs should be structured and how they get processed.

### **Types of Routing**
1. **Convention-Based Routing** - Defined in `Program.cs`.
2. **Attribute Routing** - Uses attributes to define routes directly on controllers or actions.

### **1️⃣ Convention-Based Routing**
Defined inside `Program.cs`:
```csharp
app.UseRouting();
app.UseEndpoints(endpoints =>
{
    endpoints.MapControllerRoute(
        name: "default",
        pattern: "{controller=Home}/{action=Index}/{id?}");
});
```
This means:
- Default controller is `HomeController`.
- Default action is `Index()`.
- `{id?}` is optional.

### **2️⃣ Attribute Routing**
Allows defining routes directly in controllers:
```csharp
[Route("product")]
public class ProductController : Controller
{
    [Route("details/{id}")]
    public IActionResult Details(int id)
    {
        var product = new Product { Id = id, Name = "Laptop", Price = 1000 };
        return View(product);
    }
}
```
Now, accessing `http://localhost/product/details/1` will call `Details(1)`.

## 🔗 Useful Commands
| Command | Description |
|---------|-------------|
| `dotnet new mvc` | Create a new ASP.NET Core MVC project |
| `dotnet run` | Run the project |
| `dotnet build` | Build the project |
| `dotnet watch run` | Run the project with live reload |

## 📚 Resources
- [[ASP.NET Core MVC Documentation](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview?view=aspnetcore-7.0)](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview?view=aspnetcore-7.0)
- [[Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)](https://learn.microsoft.com/en-us/ef/core/)
- [[Razor Pages Guide](https://learn.microsoft.com/en-us/aspnet/core/razor-pages/)](https://learn.microsoft.com/en-us/aspnet/core/razor-pages/)
- [[ASP.NET Core Routing](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing)](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing)

## 📜 License
This project is licensed under the **MIT License**.

---

🔥 Happy Coding! 🚀