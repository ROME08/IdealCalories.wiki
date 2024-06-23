# Page-Based Model

## Concept:
The page-based model focuses on individual pages as the primary unit of organization.
Each page handles its own logic, routing, and rendering, simplifying the structure and reducing the need for separate controllers.

## Structure:

Page: Represents a single web page and includes both the view and the logic.
Razor View (.cshtml): Contains the HTML markup and Razor syntax for rendering the UI.
Page Model (.cshtml.cs): Contains the C# code that handles the page's logic, similar to a controller in MVC.

## Example:

Index.cshtml: Contains the HTML and Razor code.
Index.cshtml.cs: Contains the C# code that handles page-specific logic (e.g., handling GET and POST requests).

# Characteristics of the Page-Based Model
## Tight Coupling of Logic and View:

Unlike MVC, where the controller is separate from the view, the page-based model combines them into a single unit.
This can simplify development by keeping related code together but may reduce the separation of concerns.

## Folder-Based Routing:

URLs map directly to the file structure, making routing straightforward and intuitive.
Example: A request to /Index would map to Pages/Index.cshtml.

## Suitability:

Well-suited for smaller applications, single-page applications, or applications where each page operates relatively independently.
Ideal for scenarios where rapid development and simplicity are priorities.