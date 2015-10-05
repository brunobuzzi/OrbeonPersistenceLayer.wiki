The user access to a new form page and this form has more than one draft. Orbeon is going to ask the user if he wants to open a form from scratch or display all available drafts.<br>
**http://orbeonIP:port/orbeon/fr/{app}/{formName}/new**
![](https://processmetamodel.files.wordpress.com/2015/10/new-n-with-autosave.jpg)
Orbeon request body of First Post:
```xml
<search>
    <drafts for-never-saved-document="true">only</drafts>
    <page-size>10</page-size>
    <page-number>1</page-number>
    <lang>en</lang>
</search>
```
Persistence Layer answer to first Post:
```xml
<documents page-size="10" search-total="2" total="2">
	<document created="2015-10-05T11:56:28.0700" draft="true" last-modified="2015-10-05T12:03:17.0700" name="2ddf095783da337a03c42a3522e9a25c618d5a22" operations="create read update delete ">
		<details/>
	</document>
	<document created="2015-10-05T12:33:26.0700" draft="true" last-modified="2015-10-05T12:33:26.0700" name="53625f2bccf4f2e399dddddd700e5456ea4c8129" operations="create read update delete ">
		<details/>
	</document>
</documents>
```
Orbeon request body of Second Post:
```xml
<search>
    <drafts for-never-saved-document="true">only</drafts>
    <query />
    <query name="nombre" path="section-1[1]/nombre[1]" type="xs:string" control="input" search-field="true" summary-field="true" match="substring" html-label="false" />
    <page-size>10</page-size>
    <page-number>1</page-number>
    <lang>en</lang>
</search>
```
Persistence Layer answer to second Post:
```xml
<documents page-size="10" search-total="2" total="2">
	<document created="2015-10-05T11:56:28.0700" draft="true" last-modified="2015-10-05T12:03:17.0700" name="2ddf095783da337a03c42a3522e9a25c618d5a22" operations="create read update delete ">
		<details>
			<detail>alberto</detail>
		</details>
	</document>
	<document created="2015-10-05T12:33:26.0700" draft="true" last-modified="2015-10-05T12:33:26.0700" name="53625f2bccf4f2e399dddddd700e5456ea4c8129" operations="create read update delete ">
		<details>
			<detail>pedro</detail>
		</details>
	</document>
</documents>
```