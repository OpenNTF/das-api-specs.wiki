Swagger UI allows you to better visualize an API defined by the OpenAPI specification.
This [on-line demo](http://petstore.swagger.io/) shows Swagger UI in action.  By default
it reads the OpenAPI specification for a pet store API and shows you the list of
operations defined by that API.  

Swagger UI also allows you to read and visualize other API specifications.  The current
specification URL is displayed in the Swagger UI ribbon:

> ![Swagger UI bar](images/swagger-bar.PNG)

Try replacing the pet store URL in the [on-line demo](http://petstore.swagger.io/)
with the permanent URL for **calendar.yaml**:

`https://rawgit.com/OpenNTF/das-api-specs/master/calendar.yaml`

When you click the **Explore** button, Swagger UI reads **calendar.yaml** and shows
you a summary of operations for the Domino calendar API.

But the real magic happens when you deploy Swagger UI to your local Domino server.
This lets you dynamically interact with DAS APIs running on the server.  You can send
API requests simply by defining parameters and clicking **Try it out!**.

> ![Try it button](images/try-it.PNG)

## Deploying Swagger UI to Domino

> **Warning:** These steps were originally tested with Swagger UI version 2.2.10.  On 19 March,
> 2017 the Swagger UI team released version 3.0.2.  Since the latest version may have unresolved
> defects, be sure to deploy the last distribution from *the 2.x branch*.

Swagger UI is a dependency-free collection of HTML, Javascript and CSS files.  To deploy
it to Domino, follow these simple steps:

- Confirm your Domino server has at least one DAS API installed and enabled.
  If you want to use Swagger UI with the calendar API, confirm your Domino
  server has at least one user mail file deployed.

- Open [the 2.x branch](https://github.com/swagger-api/swagger-ui/tree/2.x) of the 
  Swagger UI repository.

- Click **Clone or download**. Then select **Download ZIP** to copy the repository 
  to your local file system.

- Locate your Domino data directory.  In this article, we'll refer
  to this directory as **/{dominodata}**, but be sure to substitute
  your actual data directory path.

- Create a new folder called **swagger-ui** under
  **/{dominodata}/domino/html**.

- Copy the entire contents of the **dist** folder from the Swagger UI
  repository to **/{dominodata}/domino/html/swagger-ui**.

When you are finished, the contents of **/{dominodata}/domino/html/swagger-ui**
should look something like this:

```
css
fonts
images
lang
lib
index.html
o2c.html
swagger-ui.js
swagger-ui.min.js
``` 

## Using Swagger UI on Domino

Once Swagger UI is deployed, load the following URL in your browser:

`http://yourserver.yourorg.com/swagger-ui/index.html`

By default Swagger UI loads the OpenAPI specification for the pet store API.
Try replacing the pet store URL in the Swagger UI ribbon with the permanent URL for
**calendar.yaml**:

`https://rawgit.com/OpenNTF/das-api-specs/master/calendar.yaml`

When you click the **Explore** button, Swagger UI reads **calendar.yaml** and shows
you a summary of operations for the Domino calendar API.  Operations are grouped
into categories (e.g. "event list", "event", etc.).

> ![calendar API categories](images/calendar-api-categories.PNG)

To see the list of operations for a category, click one of the **List Operations**
links.  The following shows the operations for the first two categories.

> ![calendar API operations](images/calendar-operations.PNG)

To see the all the details for an operation, click one of the **Expand Operations**
links.  The following shows the "event list" GET operation.

> ![event list operation](images/calendar-event-list.PNG)

Now scroll down a bit and notice this operation requires two parameters -- **folder** and
**database**.  Enter the parameter values for an actual mail file on your server.  For
example, the following specifies a mail file at **/mail/dlawson.nsf**.

> ![event list request](images/calendar-request.PNG)

Click the **Try it out!** button and Swagger UI sends the request to your Domino server.
At this point, Domino may need to authenticate the request.  If your server is configured
for basic authentication, the browser displays a password prompt:

> ![password](images/password-prompt.PNG)

Enter the user name and password for the owner of the specified mail file and
click Login to resend the request.

> NOTE:  If your Domino server is configured for session authentication, the browser
> will not display a password prompt.  At this point, you may have to visit another
> application (e.g. iNotes) to authenticate with Domino.  Once you have authenticated,
> return to Swagger UI and resend the request.

Scroll down again to see the response.  The following shows a successful response
with an array of calendar events.

> ![event list response](images/calendar-response.PNG)

If you see a **Response Code** of 200 with an empty **Response Body**, it just
means there are no events on the calendar for the next several months.  Try
using Notes or iNotes to add an event.  Then return to Swagger UI and resend
the request.
 
## Next Steps

Now that you have used Swagger UI to make a successful request to the Domino
calendar API, here are some other things to try:

- Modify the "event list" GET request with optional parameters.  For example,
  change the **since** parameter to **2017-09-01T00:00:00Z**.  That requests
  events starting after 1 September, 2017. 

- Experiment with other operations.  For example, the event GET request requires
  three parameters -- **folder**, **database**, and **uid**.  You can copy
  any **id** property from a successful "event list" response and paste it
  into the event GET **uid** parameter.

- Customize Swagger UI itself.  For example, you can change the URL for the
  default OpenAPI specification.  Since Swagger UI is running on Domino
  it might make sense to load a DAS API specification by default.  To customize
  Swagger UI, simply edit **index.html** and look for Javascript code that 
  constructs a new `SwaggerUI` object.  You can find customization instructions
  at the [Swagger UI repository](https://github.com/swagger-api/swagger-ui)
  on GitHub.