# Creating new page

![A page is initially blank with zero elements](https://i.imgur.com/sY9zHhd.png)

# Creating new element

![Prompts the user to select type of element](https://i.imgur.com/CCI6lPt.png)
![After selecting type of element, shows the options available](https://i.imgur.com/skxn5pi.png)

# Connecting pages

![Zooming out from the page](https://i.imgur.com/9h5Dp6P.png)
![After clicking on the + sign](https://i.imgur.com/468RTaq.png)

The main problem with this current design is that it's easy to go forward (create/join pages) but it's not clear how to go backwards (break a connection but keep the existing page). This is still a work in progress and will require more experimentation in order to develop an easy-to-use and intuitive interface for joining/disconnecting pages.

## Alternative for connecting pages

![Zooming out from the page](https://i.imgur.com/pfsmkch.png)

In this design, the user is presented with a flat list of all the pages. By default, each page will connect to the next page. However, for pages with multiple choice answers the user can specify which page to skip to via the drop down menu. The drop down only lists pages after the current page to prevent loops and avoid excessive front-end validation.

The "+" buttons allow the user to create new pages before, between, or after the existing pages. In addition, the user can drag the "headers" of each page to reorder them.

Finally there will be a live-preview of the current procedure on the right side of the page.