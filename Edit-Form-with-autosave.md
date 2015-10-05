This is one of the more complex interactions between Orbeon and the Persistence layer.<br>
1- Orbeon get the form definition for the requested form (app + form-name) (get) <br>
2- Orbeon find out if the form has any draft in the repository (post)<br>
3- If the form has any draft ask the user (via dialog popup) to open the drafts (autosaved) or the current form.<br>
4.1- Orbeon get the data/draft of the form to be edited (app + form-name + document-id) (get)<br> 
4.1.1- Orbeon do a put to the persistence layer to store the form instance (app + form-name + document-id) (put) <br>
4.2- If the form has more than one draft open a Summary with all drafts.
[For 4.2 iteration see that are similar operations] (New-Form-with-more-than-one-draft)
![](https://processmetamodel.files.wordpress.com/2015/10/edit-form.jpg)