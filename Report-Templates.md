Reports can be generated in 3 different formats:

1. [Plain Text](https://techterms.com/definition/plaintext)
2. [HTML](https://www.le.ac.uk/oerresources/bdra/html/page_03.htm)
3. [Markdown](https://www.markdownguide.org/getting-started)

The format can be chosen via the configuration property `ReportTemplateFormat` eg

```csharp
var er = new ExceptionReporter() 
{ 
  Config = 
  { 
    ReportTemplateFormat = TemplateFormat.Text 
  }
}
```

## Custom Templates
You can also write your own output format using templates written in the [Handlebars](http://handlebarsjs.com/) templating engine.
To write a custom template you will need to know the variables available - see the class [ReportModel](https://github.com/PandaWood/ExceptionReporter.NET/blob/master/src/ExceptionReporting/Templates/ReportModel.cs)

```csharp
ReportCustomTemplate = "My Report for {{App.Name}}";
```

Basically, an object of type `[ReportModel]` is created and filled by ExceptionReporter before being passed to your custom template. So this class represents all the variables available to your template.

The template for plain text (used internally) also serves as an example.
```text
Application: {{App.Name}}
Version:     {{App.Version}}
Region:      {{App.Region}}
{{#if App.User}}
User:        {{App.User}}
{{/if}}
Date: {{Error.Date}}
Time: {{Error.Time}}
{{#if Error.Explanation}}
User Explanation: {{Error.Explanation}}
{{/if}}

Error Message: {{Error.Message}}
 
[Stack Traces] 
{{Error.FullStackTrace}} 
 
[Assembly References] 
{{#App.AssemblyRefs}}
  {{Name}}, Version={{Version}}
{{/App.AssemblyRefs}}

[System Info] 
{{SystemInfo}}
```


