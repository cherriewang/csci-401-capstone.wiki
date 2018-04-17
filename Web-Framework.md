Our app is built with a Node.js framework

## Front-end (Javascript, EJS, CSS)

Our client-side scripts are written in pure Javascript, and located in `public/javascripts`. Page views are built with EJS, which dynamically renders the page with information received from the route's GET response. These views are located in `/public/views`. View components that are shareable among multiple pages (such as the header and side navigation bar) are located in `public/views/partials`. Stylesheets are written in CSS and located in `/public/css`.

### `/login`

A sign-in page that is the default "index" of the web app and is the redirect if a user tries to access any other route without getting an authorization token via Passport. A single "Log in with Google" button will redirect to a Google account login page. A successful login will redirect to the recommender dashboard.

### `/recommender-dashboard`

The dashboard page that shows pending letters of recommendation. Each pending letter shows its completion status, what email it was sent to, and a deletion option. When a letter is completed, the recommender can also preview the letter (redirecting to letter-preview page) and download the letter as a pdf.

### `/template-dashboard`

### `/template-editor`

### `/form-entry`

### `/form-completed`

### `/letter-preview`

## Back-end (MongoDB)