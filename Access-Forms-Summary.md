When access to **http://myIpAddress:port/orbeon/fr/{app}/{form-name}/summary** the following service is called:<br>
**Service Type: post <br>**
**Service Output: application/xml<br>**
**Service Path: /search/{app}/{form-name}<br>**
![](https://processmetamodel.files.wordpress.com/2015/08/form-summary1.jpg)
Orbeon Input in request body (generic Summary without search):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<search>
	<query/>
	<query control="input" html-label="false" match="substring" name="completeName" path="section-1[1]/completeName[1]" search-field="true" summary-field="true" type="xs:string"/>
	<page-size>10</page-size>
	<page-number>1</page-number>
	<lang>en</lang>
</search>
```
Orbeon Input in request body (Summary with field search):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<search>
	<query/>
	<query control="input" html-label="false" match="substring" name="nombre" path="section-1[1]/nombre[1]" search-field="true" summary-field="true" type="xs:string">
     John Smith
    </query>
	<page-size>10</page-size>
	<page-number>1</page-number>
	<lang>en</lang>
</search>
```
Persistence Layer Output Example:
```xml
<documents xmlns:ev="http://www.w3.org/2001/xml-events" xmlns:f="http//www.orbeon.com/function" xmlns:frf="java:org.orbeon.oxf.fr.FormRunner" xmlns:odt="http://orbeon.org/oxf/xml/datatypes" xmlns:oxf="http://www.orbeon.com/oxf/processors" xmlns:p="http://www.orbeon.com/oxf/pipeline" xmlns:saxon="http://saxon.sf.net/" xmlns:sql="http://orbeon.org/oxf/xml/sql" xmlns:xf="http://www.w3.org/2002/xforms" xmlns:xi="http://www.w3.org/2001/XInclude" xmlns:xpl="java:org.orbeon.oxf.pipeline.api.FunctionLibrary" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:xxf="http://orbeon.org/oxf/xml/xforms" page-size="10" search-total="5" total="5">
	<document created="2015-10-02T14:03:36.0700" draft="true" last-modified="2015-10-02T14:04:32.0700" name="fbc49b84084d517ff6146ca57f3a34c7d5330065" operations="create read update delete ">
		<details>
			<detail>bruno</detail>
		</details>
	</document>
	<document created="2015-10-02T13:59:55.0700" draft="false" last-modified="2015-10-02T13:59:55.0700" name="fbc49b84084d517ff6146ca57f3a34c7d5330065" operations="create read update delete ">
		<details>
			<detail>bruno</detail>
		</details>
	</document>
	<document created="2015-10-02T14:00:03.0700" draft="false" last-modified="2015-10-02T14:00:03.0700" name="672a9caa1eb2d213d6f6ec46843f038bb3969a61" operations="create read update delete ">
		<details>
			<detail>juan</detail>
		</details>
	</document>
</documents>
```