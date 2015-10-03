This is one of the more complex interactions between Orbeon and the Persistence layer.<br>
1- Orbeon get the form definition for the requested form (app + form-name) (get) <br>
2- Orbeon get the data of the form to be edited (app + form-name + document-id) (get)<br>
3- Orbeon do a put to the persistence layer to store the form instance (app + form-name + document-id) (put) <br>
Service 1<br>
**Service Type: get<br>**
**Service Output: application/xml<br>**
**Service Path: /crud/{app}/{form-name}/form/form.xhtml?document={document-id}<br>**
Service 2<br>
**Service Type: get<br>**
**Service Output: application/xml<br>**
**Service Path: /crud/{app}/{form-name}/data/{document-id}/data.xml<br>**
Service 3<br>
**Service Type: put<br>**
**Service Path: /crud/{app}/{form-name}/data/{document-id}/data.xml?valid={aBoolean}<br>**

![](https://processmetamodel.files.wordpress.com/2015/08/view-edit-form.jpg)