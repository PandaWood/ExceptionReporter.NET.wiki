To include the Exception Reporter within your application either add a Reference to **ExceptionReporter.NET.dll** to your project (and manually include the dependencies of DotNetZip and SimpleMapi) or use Nuget - see https://www.nuget.org/packages/ExceptionReporter/


## Install-Package ExceptionReporter

- add a namespace reference to _ExceptionReporting_ (ie "using ExceptionReporting")
- Add code to show the Exception Reporter (see Examples below)

#### Example 1 - Explicit exception

```
 using ExceptionReporting;
 //...
 
 try {
    //... some code
 }
 catch (Exception exception) 
 {
     ExceptionReporter reporter = new ExceptionReporter(); 

     reporter.Config.AppName = "PhotoFuzz";
     reporter.Config.CompanyName = "Fuzz Pty Ltd";
     reporter.Config.TitleText = "PhotoFuzz Error Report";
     reporter.Config.EmailReportAddress = "support@fuzz.com";
     reporter.Config.ShowSysInfoTab = false;   // all tabs are shown by default
     reporter.Config.ShowFlatButtons = true;   
     reporter.Config.TakeScreenshot = true;   // attached if sending email
     reporter.Config.FilesToAttach = new[]() { "c:/file.txt" }; // any other files to attach (if sending via email)
     reporter.Config.MailMethod = ExceptionReportInfo.EmailMethod.SMTP;  // can also choose EmailMethod.WebService or SimpleMAPI
     reporter.Config.SmtpServer = "127.0.0.1";
     reporter.Config.SmtpPort = 2500;
     reporter.Config.SmtpUsername = "";
     reporter.Config.SmtpPassword = "";
     reporter.Config.SmtpFromAddress = "test@test.com";
     reporter.Config.EmailReportAddress = "support@fuzz.com";
     reporter.Config.SmtpUseSsl = false;    

     // files to attach are automatically zipped into a single file and attached, if sending via email 
     //.. various other config available

     reporter.Show(exception);  // reporter.Send(exception) will send report silently if Method is SMTP or WebService
  }
```

#### Example 2 - WinForms unhandled exception

```
 using ExceptionReporting;
 //...
 
 Application.ThreadException += new ThreadExceptionHandler().ApplicationThreadException;
 //...
 internal class ThreadExceptionHandler
 {   
     public void ApplicationThreadException(object sender, ThreadExceptionEventArgs e)
     {
         ExceptionReporter reporter = new ExceptionReporter();
         reporter.Show(e.Exception);
     }
 }
```
