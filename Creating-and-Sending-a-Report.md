When the option to Show a dialog is set, there are 3 ways to get a report to the developer:

![](ScreenshotCreateReportButtons.png)

### Copy

Copy a formatted plain-text report (see below) to the clipboard

### Save

Save a formatted plain-text report to file. The user will be prompted to select the location and name of the text file to save

### Send

Sends a formatted report to an Email address or WebService:

- SMTP: an e-mail is sent directly to the e-mail address configured Note: the application's configuration must be set with a valid SMTP Server, to and from e-mail addresses, and, where necessary, SMTP authentication username and password.

- Simple MAPI: the user's email client will be launched and automatically populated with a Formatted Exception Report. The _subject_ and _recipient_ (derived from configuration) are used to populate the relevant fields. By using MAPI, the user is able to modify the message and addresses as they normally would when using their email client. Note: For _Simple MAPI_ to work, the user must have a suitable mail client installed (eg Outlook, Windows Mail).

- WebService: A JSON packet is sent via HTTP "POST" to a RESTful URL - configuration property is *WebServiceUrl*
A .NET Core project demonstrating the requirements is in the main solution - [WebService.ExceptionReporter](https://github.com/PandaWood/ExceptionReporter.NET/tree/master/src/WebService.ExceptionReporter)

