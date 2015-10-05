The user access to a new form page and this form has one draft. Orbeon is going to ask the user if he wants to open the saved draft or open a form from scratch.<br>
**http://orbeonIP:port/orbeon/fr/{app}/{formName}/new**
![](https://processmetamodel.files.wordpress.com/2015/10/new-1-with-autosave1.jpg)
Orbeon POST request body:
```xml
<search >
	<drafts for-never-saved-document="true">only</drafts>
	<page-size>10</page-size>
	<page-number>1</page-number>
	<lang>en</lang>
</search>
```