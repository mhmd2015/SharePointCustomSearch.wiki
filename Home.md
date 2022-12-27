To build a custom search in Blazor that consumes SharePoint REST API and includes a Bootstrap Search Box, Refiners, Paging, and Hover content, you will need to do the following:

[[https://raw.githubusercontent.com/mhmd2015/SharePointCustomSearch/master/Search%20Diagram.png]]



Create a new Blazor project in Visual Studio.

Add the Bootstrap NuGet package to your project.

Add a Search Box component to your page, using the Bootstrap input-group and form-control styles. You can use the @bind-value attribute to bind the search query to a property in your component.

Add a button to initiate the search, and bind it to a method in your component using the @onclick attribute.

In the search method, call the SharePoint REST API to retrieve search results based on the query entered in the SearchBox. You can use the HttpClient class to make HTTP requests to the API.

Display the search results using a grid or table, and include columns for the relevant fields, such as the title and description of the search results.

Add refiners to allow the user to filter the search results by various criteria. You can use the SharePoint REST API to retrieve the available refiners and their values, and display them using checkboxes or a dropdown menu.

Add paging to the search results, so that only a certain number of results are displayed at a time. You can use the @page directive and the Pager component from the Bootstrap NuGet package to implement paging.

[[https://raw.githubusercontent.com/mhmd2015/SharePointCustomSearch/master/Search%20MindMap.png]]


Add hover content to display additional information about each search result when the user hovers over it. You can use the @onmouseover and @onmouseout attributes to show and hide the hover content.