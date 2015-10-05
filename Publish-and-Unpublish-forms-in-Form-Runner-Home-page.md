![](https://processmetamodel.files.wordpress.com/2015/10/publish-form-runner.jpg)
<br>Publish or Unpublish a Form Definition from **http://myIpAddress:port/orbeon/fr/**<br> 

The service change the node [available] of the latest form definition named {form-name} in the Orbeon Application {app}.<br>
`switchAvailable` method perform this operation in GemStone (see diagram)<br>
To Publish `<available>true</available>`<br>
To Unpublish `<available>false</available>`<br>
The node `<available>` is inside the node `<metadata>`<br>
![](https://processmetamodel.files.wordpress.com/2015/08/service-form-runner-publish.jpg)