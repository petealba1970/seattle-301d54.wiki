   JQuery allows us to do common tasks in javascript in a much simpler way. Things like selecting elements, performing tasks and handling events are all made simpler through JQuery. To handle these things, we use JQUERY methods. The jQuery () function lets us find elements. The jQuery methods work in all browsers which makes it very powerful and requires no fallback code. To use Jquery, we need scripts in our HTML.
  In JQuery, we may select more than one element, such as a list. This is known as a matched set. Jquery methods can also retrieve and update contents of the elements. When we use .html() method, we retrieve the content of the first item if there are multiple items. Updating a list using html() will update all of the elements. To create a JQuery object we must find the matching nodes in the dom tree, create the jquery object and store references to the nodes in the Jquery object. We can store the reference in a variable to use it again. 
   Implicit iteration allows us to update all of the elements in a jQuery selection without using loops. We can use the .each() method rather than a loop. We can also use multiple methods on the same elements, known as Chaining. The .ready() method checks to see if a page is ready before executing code.
.html() is used to retrieve data
$('ul').html();
.text() retrieves the text from a jquery selection.
$('ul').text();
.replaceWith();
.remove(); can also be used to update elements
We can also insert new elements
.before();
.after();
.prepend();
append();
Getting and setting attributes
.attr()
.addClass()
.removeAttr()
.removeClass()
