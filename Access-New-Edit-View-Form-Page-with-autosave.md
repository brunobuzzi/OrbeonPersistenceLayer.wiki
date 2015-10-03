This is one of the more complex interactions between Orbeon and the Persistence layer.<br>
1- Orbeon get the form definition for the requested form (app + form-name) (get) <br>
2- Orbeon find out if the form has a draft in the repository (/search/{app}/{form-name}) (post)<br>
3- If the form has a draft ask the user (via dialog popup) to open the draft (autosaved) or the current form.<br>
4- Orbeon get the data/draft of the form to be edited (app + form-name + document-id) (get)<br> 
5- Orbeon do a put to the persistence layer to store the form instance (app + form-name + document-id) (put) <br>
Service 1<br>
**Service Type: get<br>**
**Service Output: application/xml<br>**
**Service Path: /crud/{app}/{form-name}/form/form.xhtml?document={document-id}<br>**
Service 2<br>
**Service Type: post<br>**
**Service Output: application/xml<br>**
**Service Path: /search/{app}/{form-name}<br>**
Service 3<br>
**Service Type: get<br>**
**Service Output: application/xml<br>**
**Service Path: /crud/{app}/{form-name}/data/{document-id}/data.xml<br>**
Service 4<br>
**Service Type: put<br>**
**Service Path: /crud/{app}/{form-name}/data/{document-id}/data.xml?valid={aBoolean}<br>**
![](https://processmetamodel.files.wordpress.com/2015/10/new-edit-view-with-autosave.jpg)