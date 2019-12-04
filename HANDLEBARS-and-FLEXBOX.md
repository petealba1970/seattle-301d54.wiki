    Handlebars is a way to use templates in our code. It is based on the Mustache language but has been 
improved upon.
It can be used separately from HTML for cleaner code. Handlebars can be downloaded and then used by writing a script in the code. There is also a hosted version that can be used.
From File
<script src="handlebars-v2.0.0.js"></script>
 From CDN
<script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>
 Once we have the library, a script can be written for specific templates that we can use.
   Handlebars doesn't allow you to write JavaScript directly within templates. Instead, it gives you helpers. These are JavaScript functions that you can call from your templates, and help you reuse code and create complex templates.

  Flexbox gives us a more efficient way to layout our containers, spacing and distribution even if we are uncertain of the sizes of elements. The main idea behind the flex layout is to give the container the ability to alter its items' width/height (and order) to best fill the available space (mostly to accommodate to all kind of display devices and screen sizes). A flex container expands items to fill available free space or shrinks them to prevent overflow. Flexbox is best used for complex sites that need to change their layout in different situations.
Example of code
            .container {
  display: flex; 
We create the order we want the elements to appear in
.item {
  order: <integer>; 
}
  Among other things, Flexbox lets us choose the direction the elements will show up (left to right or right to left) as well as allowing for added children to a container.
} 