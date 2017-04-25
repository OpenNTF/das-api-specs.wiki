It's easy to generate DAS client code from an OpenAPI specification.
For example, starting with the **calendar.yaml** specification, you can
generate client code for the Domino calendar API.  You can choose
the platform / language that fits your needs.  Generate a client for
Android, C#, Node.js, Java, PHP or Ruby -- just to name a few
options.

## Generate client code with the Swagger Editor

The easiest way to generate client code is to use the
[online Swagger Editor](http://editor2.swagger.io).  Start by loading
this URL in a browser:

`http://editor2.swagger.io`

Next, choose the Import URL command from the Swagger Editor's File menu.

> ![import URL command](images/import-url-cmd.PNG)

This displays a dialog like this:

> ![import URL dialog](images/import-url-dlg.PNG)

Type in the permanent URL for one of the DAS API specifications.
For example, this is the permanent URL for **calendar.yaml**:

`https://rawgit.com/OpenNTF/das-api-specs/master/calendar.yaml`

When you click the **Import** button, the Swagger Editor loads
**calendar.yaml** and renders a visualization of the API on the right
side of the browser.

> ![editor right pane](images/editor-right.PNG)

Now select **Generate Client** from the Swagger Editor menu:

> ![generate client menu](images/generate-client.PNG)

Select the platform / language of your choice and the Swagger Editor
generates a ZIP file you can download to your local file system.

## Generate client code with the Swagger Codegen project 

The Swagger Editor uses the Swagger Codegen library to generate code.
Swagger Codegen is very flexible.  For example, when generating a Java
client, Swagger Codegen allows you to specify package names for the API
and model classes.  To keep things simple, Swagger Editor doesn't expose
all of the flexibility of Swagger Codegen.  If you need more control over
the generated code, please visit the
[Swagger Codegen repository](https://github.com/swagger-api/swagger-codegen)
on GitHub. 