This is one of the more complex interactions between Orbeon and the Persistence layer.<br>
1- Orbeon get the form definition for the requested form (app + form-name) (get) <br>
2- Orbeon find out if the form has any draft. (in this case it does not and the post of this call is not displayed in the diagram)<br>
3- Orbeon get the data of the form to be edited (app + form-name + document-id) (get)<br>
4- Orbeon do a put to the persistence layer to store the form instance (app + form-name + document-id) (put) <br>


![](https://processmetamodel.files.wordpress.com/2015/08/edit-form-02.jpg)