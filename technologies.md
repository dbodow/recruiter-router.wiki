# Technologies Used

\<ReactRouter /\> will be built with `MongoDB`, `Express`, `React`/`Redux`, and `Node.js` (MERN stack). In addition, `OAuth 2.0` will be incorporated to manage user authentication with Passport. We may use `Chart.js` to present analytics to users.

The primary technical challenges will be:
  - Filling in custom content on the user's slice for each tag they generate.
  - Generating custom link/URLs for each company the user specifies.
  - Modelling the routes on the back-end to allow for custom URLs to be generated for a particular company; the template controller will be responsible for parsing the URL params for user and company name to render the appropriate show.jade portfolio page.
  - Dealing with `MongoDB`'s design patterns of more denormalized state compared to SQL design patterns.
  - Building routes and controllers in `Express` with less boilerplate than Rails provided.
  - Modifying the HTML file in the current portfolio template we use to Jade.