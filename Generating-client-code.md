It's easy to generate DAS client code from an OpenAPI specification.
For example, starting with the **calendar.yaml** specification, you can
generate client code for the Domino calendar API.  You can choose
the platform / language that fits your needs.  Generate a client for
Android, C#, Node.js, Java, PHP or Ruby -- just to name a few
options.

## Generate client code from the Swagger Editor

The easiest way to generate client code is to use the
[online Swagger Editor](http://editor.swagger.io).  Start by loading
this URL in a browser:

`http://editor.swagger.io`

Next, choose the Import URL command from the Swagger Editor's File menu.

> ![import URL command](images/import-url-cmd.PNG)

This displays a dialog like this:

> ![import URL dialog](images/import-url-dlg.PNG)

Type the in the permanent URL for one of the DAS API specifications.
For example, this is the URL for **calendar.yaml**:

`https://rawgit.com/OpenNTF/das-api-specs/master/calendar.yaml`

## Generate client code with the Swagger Codegen project 

To be completed ...