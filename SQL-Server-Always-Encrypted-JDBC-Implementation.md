###  Implementations
**1.**	Encrypt Table columns and see the master key path
        <img src="https://i.imgur.com/55FO9zE.jpg" alt="Master Key">
 
**2.**	See the certificate in microsoft certification center.(Start -> Run -> mmc.exe
Add/Remove Snapin -> Certificates snapin)
 <img src="https://i.imgur.com/WFR4gIN.jpg" alt="Certification Center"> . 

 If application server and DB is located diferent machines, take export from Certification Center by clicking on certificate or use powershell code below. You should change master key path with your value and Password which we gave as "Demo" and export folder (C:/temp) and DnsName (is the name of certificate in mmc.exe) as yours.

 
`$MyCert = Get-ChildItem Cert:\CurrentUser\My\3B61D4053D200F07DD2D119ED953728E5BE9EF77-DnsName "Always Encrypted Auto Certificate1.cer"`

`$pwd = ConvertTo-SecureString -String "Demo" -Force –AsPlainText`

`Export-PfxCertificate -CertStoreLocation Cert:\CurrentUser\My\3B61D4053D200F07DD2D119ED953728E5BE9EF77-FilePath C:\Temp\MyCert.pfx -Password $pwd`

**3.**	Download JCE jars from [[https://www.oracle.com/technetwork/java/javase/downloads/jce-all-download-5170447.html|Oracle JCE]]

(**If you use IBM WAS download it from** [[https://www14.software.ibm.com/webapp/iwm/web/preLogin.do?source=jcesdk|IBM Websphere Application Server WAS]])
These jars must be copy and replaced into **<jdk-home>/jre/lib/security** folder

**4.**	Download **Microsoft JDBC Driver** for Sql Server 2017 from [[https://docs.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server?view=sql-server-2017|SqlJDBC Download]]
	* Copy the **sqljdbc_auth.dll** file(select the proper version x86/x64 based on jdk type) into **<jdk-home>/bin** folder. This dll can be stored under system32 folder but it’s not recommended
	* Add jdbc jar library into project/application server.

If you are using **Glassfish** add **sqljdbc_auth.dll** and jdbc jars under **<domain-home>/lib/ext** folder

**5.**	Add parameter columnEncryptionSetting=Enabled into connection url or connection pool parameters.

***

### EXCEPTIONS
**1.** 	**Windows native error**

Solution Proposal: Change field into plain text and encrypt field again.

**2.**	**com.microsoft.sqlserver.jdbc.SQLServerException: Internal error while decryption:  Illegal key size**

Solution Proposal: Check the JCE jars are valid

**3.**	**Certificate with thumbprint 3B61D4053D200F07DD2D119ED953728E5BE9EF77 not found in certificate store My in certificate location CurrentUser. Verify the certificate**
**path in the column master key definition in the database is correct, and the certificate has been imported correctly into the certificate location/store.**

Solution Proposal: 

*****  	Verify the certificate thumbprint is equal to master key path. 
 
*****	If not equal, get the correct certificate with thumprint expressed in log.

*****	If equal, log in windows by user expressed in jdbc connection pool and install certificate into correct path.

(If keypath of master key starts with “currentuser/my” load certificate in windows certification center/current user, 

keypath of master key starts with “localmachine/my” load certificate in windows certification center/localmachine.)

**4.**	**Caused by: java.lang.SecurityException: Jurisdiction policy files are not signed by trusted signers!**

Solution Proposal: Check the JCE jars are valid


