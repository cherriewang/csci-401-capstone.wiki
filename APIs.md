### HTML 2 PDF Rocket

https://www.html2pdfrocket.com/

We used HTML 2 PDF Rocket, a service that converts HTML pages into PDFs, invoked via pure Javascript. The service has a free payment model at low volumes of conversions, with 200 free conversion credits per month. This was more than enough for the use case of our letter generator and our current expected number of users. Our strategy to convert letters into PDFs is to first display the completed letter (including letterhead and signature) on the letter preview page. Then, an API call to HTML 2 PDF Rocket converts the preview page into a PDF and then downloads it.

### Google Sign-in & Authentication (Passport)