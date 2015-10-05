![](https://processmetamodel.files.wordpress.com/2015/10/publish-form-runner.jpg)
<br>When Publish or Unpublish a Form Definition from **http://myIpAddress:port/orbeon/fr/** the following Service is called: <br>
**Service Type: put<br>**
**Service Path: /crud/{app}/{form-name}/form/form.xhtml<br>**

The service change the node [available] of the latest form definition named {form-name} in the Orbeon Application {app}<br>
To Publish `<available>true</available>`<br>
To Unpublish `<available>false</available>`<br>
The node `<available>` is inside the node `<metadata>`<br>
![](https://processmetamodel.files.wordpress.com/2015/08/service-form-runner-publish.jpg)