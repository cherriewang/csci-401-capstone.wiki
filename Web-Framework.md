Our app is built with a [Node.js](https://nodejs.org/) framework.

## Front-end (Javascript, EJS, CSS)

Our client-side scripts are written in pure Javascript, and located in `public/javascripts`. Page views are built with [EJS](http://ejs.co/), which dynamically renders the page with information received from the route's GET response. These views are located in `views/pages`. View components that are shareable among multiple pages (such as the header and side navigation bar) are located in `views/partials`. Stylesheets are written in CSS and located in `/public/css`.

### `/login`

A sign-in page that is the default "index" of the web app and is the redirect if a user tries to access any other route without getting an authorization token via [Passport](http://www.passportjs.org/). A single "Log in with Google" button will redirect to a Google account login page. A successful login will redirect to the recommender dashboard.

### `/recommender-dashboard`

The dashboard page that shows pending letters of recommendation. Each pending letter shows its completion status, what email it was sent to, and a deletion option. When a letter is completed, the recommender can also preview the letter (redirecting to letter-preview page) and download the letter as a pdf. Recommenders can also send new letter of recommendation forms after inputting a target email and a preexisting template to use. A new page (/form-entry) is generated with URL parameters unique to the form.

### `/template-dashboard`

The dashboard page that shows the available templates built for the recommender. The dashboard allows editing of preexisting templates or creation of new ones.

### `/template-editor`

The template editor page allows the creation of a new template or the editing of a preexisting one. A template consists of a name, a boilerplate body, a set of questions with associated tags and fill-text (which are inserted into the body after form completion), and upload options for letterheads and footers. Questions can be in the form of a short answer Text question, a Radio Button question, or a Checkbox question*. Questions can be toggleable to be optional or required. Upon clicking the submit button (and passing validation checks for form completion), a POST request is sent to save the template and the user is redirected to template dashboard.

*Because Checkbox questions can have multiple selections, each selection has its own tag and fill-text.

### `/form-entry`

The form page for recipients to fill out, based off the template that the recommender chose when sending the initial email. The page contains a URL parameter that is unique to the form. The way this parameter is generated can be found in the recommender-dashboard route upon sending a form in a POST request:

```
email_lines.push('To: ' + toEmail);
email_lines.push('Content-type: text/html;charset=iso-8859-1');
email_lines.push('MIME-Version: 1.0');
email_lines.push('Subject: Invitation to Fill Recommendation Letter Questionairre');
email_lines.push('');
var url = encodeURI('http://localhost:3000/form-entry/' + form.getLink());
email_lines.push('<p>Please click the following questionairre <a href = "' + url + '">link.</a></p>');

var email = email_lines.join('\r\n').trim();
var base64EncodedEmail = new Buffer(email).toString('base64');
base64EncodedEmail = base64EncodedEmail.replace(/\+/g, '-').replace(/\//g, '_');
```

### `/form-completed`

### `/letter-preview`

## Back-end (Node, Express, MongoDB)

As stated above, this is a Node.js application. We used [Express.js](https://expressjs.com/) as our web framework and placed all routing Express files for our project in the `routes` directory. We are using [MongoDB](https://www.mongodb.com/) for our database and [Mongoose](http://mongoosejs.com/) to provide object modelling and schema design. All of our object models are located in the `models` directory. The root level `db.js` file initializes Mongoose and exports it for use in the rest of the application. Configuration files used for Passport are found in the `config` directory.