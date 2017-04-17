Throughout the course of this undertaking, our team used many tools to assist us. Any project involving five people will necessarily encounter obstacles due to differing schedules and availability. To overcome this, our team often cooperated remotely, and couldn't discuss the project face-to-face. We achieved this with several collaboration tools.  
  
In pursuit of design excellence, the team drew inspiration from many online sources to implement the most responsive and user-friendly interfaces on the website. Several design tools aided us in the endeavor.  

# Collaboration Tools  
Our team made extensive use of several tools to facilitate communication and effective collaboration. The following tools allowed us to work cohesively while working remotely from each other.   
## GitHub and Git
Git, a version control tool, allows our team to coordinate work on different files and parts of a project without worrying about stepping on each other's toes.  
  
Our git repository was stored on GitHub. GitHub's issue tracking features allowed us to report on bugs and features in development to the whole team. GitHub Pages allowed our repository to be accessible via URL to the public.    
![slack](https://www.icescrum.com/wp-content/uploads/2015/06/app-200x200.png)
## Slack  
Slack is cloud-based team communication tool. Our team used Slack as a primary communication tool during the development of our project. The ability to create separate channels for separate channels is an invaluable asset while working collaboratively on a multi-faceted project.
  
  
  
# HTML/CSS Design Tools  
During the course of the project, our team relied upon several design tools to ensure consistency and quality in our css. The following tools allowed us to achieve the sleek, and aesthetic user experience we set out to create in this endeavor.  
  
 ![Bootstrap](https://pkp.sfu.ca/wp-content/uploads/2016/09/bootstrap-logo.png)  
## Bootstrap  
Bootstrap is a collection of css frameworks that focus on responsive, mobile-friendly design. By implementing and altering their templates, we are able to allow our website to be multi-platform and user-friendly. The way this feature works is by defining, in css, different column widths based upon the width of the browser viewing the content. Resizing the browser window brings the elements on the page closer together, but before the elements collide, the column widths are redefined and the elements stack neatly upon eachother.  
  
![Desktop to mobile change](https://github.com/krkimery/krkimery.github.io/blob/master/wiki/splash%20diagram.jpg) 
_Image 1: With the Bootstraps template, content is resized to fit the browser window nicely._ 
  
Bootstraps CSS templates were used in the development of the Splash, and individual content pages.  
  
  
## W3.CSS  
W3.CSS is a free, fair-use tool that provides responsive, aesthetic css frameworks. In our site design, we needed to find a balance between overwhelming amounts of information and minimalist appearance. Using W3 cards allows us to provide detailed information for each hero, villain, and organization with minimal clutter.  
  
![Example of cards layout](https://github.com/krkimery/krkimery.github.io/blob/master/wiki/cards%20diagram.jpg)
_Image 2: An example of the cards inspired by W3 School's CSS._
  
W3 School's CSS templates were used in the development of the the Hero, Villain, and Organization table pages.  
  
  
# Javascript Design Tools  
Two core goals of this project were depth of information and ease of use. However, as the amount of data hosted by our site grew, the average time spent searching for one specific villain or hero grew exponentially. Our two most important design ideals were seemingly at odds with each other.  
  
However, with the assistance of several Javascript scripts we were able to create clever, effective solutions to this dilemma. Specifically, we implemented sorting and pagination with Javascript. These two approaches allowed us to present large volumes of data in an efficient, user-friendly manner while maintaing the aesthetics of the rest of the site.
   
## Sorting
Each of our three "model" pages (Superhero, Supervillain, Organization) contains a table which references the specific HTML pages of each of the entities of our models. As new entities are created and added to these tables, the number of rows grows. Past a certain point the user is forced to scroll down the page, losing sight of the column headers, and ultimately losing track of the data. Each row contains five attributes, which act as columns in the table. To assist the end user in their search for their desired endpoint, we have implemented Javascript sorting for our tables. 
  
By treating each row, and in turn each element in that row, as instances in an array, we are able to construct a while loop to sort the table. Each index in the array is checked against the next element to see if its alphanumeric value exceeds that of its neighbor. This function is called after the user clicks the header of the column they wish to sort. The end result is a table of columns that are each alphabetically sort-able. 
  
## Pagination  
  
![Pagination example](https://github.com/krkimery/krkimery.github.io/blob/master/wiki/pagination%20diagram.JPG)  
_Image 3: An example of pagination in use on one of the model page's tables. Buttons allow intuitive, effective movement between several screens worth of data._  
  
Pagination is the practice of breaking up a long list of elements into several, smaller lists. Our problem of overwhelming amounts of data slowing down the customer is alleviated by divvying the daunting rows of data into much more manageable "bite-sized" snippets of data.   
  
In Javascript, pagination is achieved by declaring a desired maximum number of rows for each page, and then dividing the total number of rows by this desired value, rounding up. New HTML elements are created at the bottom of the page, linking to the other pages of the table. Naturally, checks must be in place to ensure that the user doesn't try and navigate outside of the bounds of the table by using the "next" and "previous" buttons. This is a simple task when storing the elements of the table in an array and checking the index of the current element.  
  
The combination of Javascript pagination and sorting is a powerful one. The user is able to organize the data in any way they see fit, and then easily, quickly navigate between short, easily-readable pages of rows. With this one-two punch, our team is able to conquer the aforementioned dilemma of size versus ease of use.  