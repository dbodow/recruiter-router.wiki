\<ReactRouter /\> will be built with MongoDB, Express, React/Redux, and Node.js. In addition Oauth 2.0 will be incorporated to support login with Facebook and Google.

The primary technical challenges will be:
   - Filling in custom content on the user's slice for each tag they generate.
   - Generating custom link/URLs for each company the user specifies.
   - Modeling the routes on the back-end to allow for custom URLs to be generated for a particular company; the controller for the template will be responsible for parsing the URL params for user and company name to render the appropriate show.jade portfolio page.
   - Modifying the HTML file in the current portfolio template we use to Jade   