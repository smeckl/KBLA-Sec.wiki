The Collection Agent requires a digital certificate to run.  The certificate allows a client to establish an SSL connection to it.  The certificate can be created using tools provides with Visual Studio.  The first step is to create a Certificate Authority (CA) certificate that will be used to establish a trust hierarchy for all machines that communicate with the Collection Agent:

    makecert -n "CN=CollectionAgentCA" -r -sv CollectionAgentCA.pvk CollectionAgentCA.cer

Next, an SSL certificate must be created on each of the Collection Agent hosts, using the CollectionAgentCA certificate as the signing certificate.  The following steps must be run on each computer that the Collection Agent is installed on:

    makecert -sk <workstation_name> -iv CollectionAgentCA.pvk -n "CN=<workstation_name>" -ic CollectionAgentCA.cer <workstation_name>.cer -sr currentuser -ss My

This will use the CollectionAgentCA root certificate to create a digital certificate for the workstation and store it in the user's certificate store.  

Lastly, the CollectionAgentCA root certificate must be installed in the Trusted Root Certificate store.  This can be done through the Windows UI with the following steps provide by Microsft:

1. Open the certificate snap-in. For more information, see How to: View Certificates with the MMC Snap-in.
2. Open the folder to store the certificate, either the Local Computer or the Current User.
3. Open the Trusted Root Certification Authorities folder.
4. Right-click the Certificates folder and click All Tasks, then click Import.
5. Follow the on-screen wizard instructions to import the TempCa.cer into the store.

This certificate setup should be used only for development and testing.  For production use, proper certificates should be acquired from either a trusted Certificate Authority or an Active Directory server.