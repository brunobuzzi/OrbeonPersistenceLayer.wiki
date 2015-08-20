When a user click "Publish" button inside Form Builder two services are called.
The first one is to get the current version of the Form Definition (the user will create a new version or will overwrite the current).
The second sevice save the new Form Definition.<br>
Service 1<br>
**Service Type: get<br>**
**Servide Output: application/xml<br>**
**Service Path: /crud/{app}/{form-name}/form/form.xhtml<br>**
Service 2<br>
**Service Type: put<br>**
**Servide Consumes: application/xml<br>**
**Service Path: /crud/{app}/{form-name}/form/form.xhtml?document={document-id}<br>**
![](https://processmetamodel.files.wordpress.com/2015/08/publish-form-definition.jpg)