      EJS PARTIALS
  Partials come in handy when you want to reuse the same HTML across multiple views. We define that reusable bundle of code in a file and include it wherever we need it.
For a reuasable navigation bar at the top of multiple pages:

<!-- views/partials/navbar.ejs -->
    <div class="header clearfix">
        <nav>
            <ul class="nav nav-pills pull-right">
                <li role="presentation"><a href="/">Home</a></li>
            </ul>
            <h3 class="text-muted">Node.js Blog</h3>
        </nav>
    </div>
In EJS, any JavaScript or non-HTML syntax you include in your templates is always surrounded by <% %> delimiters.
A partial for a navbar
<div class="container">
            <%- include('partials/navbar') %>
A partial for a footer
<div class="container">
            <%- include('partials/navbar') %>
            <div>
                <h2>POST_TITLE</h2>
                <p>by <a href="#">POST_AUTHOR</a></p>
                <p>POST_CONTENT</p>
                <hr>
            </div>
            <%- include('partials/footer') %>
        </div>
            <div class="jumbotron">
                <h1>All about Node</h1>
                <p class="lead">Check out our articles below!</p>
            </div>