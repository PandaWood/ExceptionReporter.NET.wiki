When the option to Show a dialog is set, there are 3 ways to get the exception *report*:

![](ScreenshotCreateReportButtons.png)

### Copy

Copy to clipboard (then send it manually eg via chat/email)

### Save (to file)

The user will be prompted to select the location and name of the file to save

### Send/Email
Sends a report to an Email address or WebService.

- The button will say "Send" if `SendReportMethod` is `WebService` otherwise "Email"

- Attachments will include all configured files (see `ExceptionReportInfo.FilesToAttach`) and if `TakeScreenshot` is true, the screenshot JPEG file

- For Email, files are attached to the email in a single compressed ZIP file. If any of the files to be attached are already zip files (ie end in ".zip") they will be added as separate attachments (just to avoid Russian Dolls with zip files)

Send via 3 methods (see configuration class `ExceptionReportInfo` property `SendReportMethod`):

- SMTP: an e-mail is sent to the e-mail address configured (`EmailReportAddress`). For SMTP settings see `ExceptionReportInfo` class properties `SmtpServer`, `SmtpFromAddress`, and where necessary, `SmtpUsername` and `SmtpFromAddress`. Also `SmtpUseSsl`, `SmtpMailPriority`, `SmtpPort` and `SmtpUseDefaultCredentials` etc can also be set.

- Simple MAPI: the user's email client will be launched and automatically populated with an exception report. The _subject_ and _recipient_ (derived from configuration) are used to populate the relevant fields. 
By using MAPI, the user has the advantage of being able to modify the message as they normally would when using their email client. Note: For _Simple MAPI_ to work, the user must have a suitable mail client installed (eg Outlook, Windows Mail). This is somewhat of a risk, however, I have found most professional/corporate users have no issues with this, so might be a reasonable option for some products

- WebService: A JSON packet is sent via HTTP **POST** to a RESTful URL - configuration property is *WebServiceUrl*
A .NET Core project demonstrating the requirements is in the main solution - [WebService.ExceptionReporter](https://github.com/PandaWood/ExceptionReporter.NET/tree/master/src/Demos/WebService)

