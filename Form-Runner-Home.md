![](https://processmetamodel.files.wordpress.com/2015/10/form-runner.jpg)
When access to **http:/myIpAddress:port/orbeon/fr/** the following Service is called: <br>
**Service Type: get<br>**
**Servide Output: application/xml<br>**
**Service Path: /form<br>**
![](https://processmetamodel.files.wordpress.com/2015/08/service-form-runner.jpg)
Persistence Layer Output Example:
```xml
<forms>
   <form>
      <application-name>providers</application-name>
      <form-name>new-provider</form-name>
      <title>New Provider</title>
      <description></description>
      <last-modified-time>2015-08-19T12:33:28.0700</last-modified-time>
      <available>true</available>
    </form>
    <form>
       <application-name>clients</application-name>
       <form-name>new-clients</form-name>
       <title>New Client</title>
       <description></description>
       <last-modified-time>2015-08-19T13:35:57.0700</last-modified-time>
       <available>true</available>
    </form>
</forms>
```

