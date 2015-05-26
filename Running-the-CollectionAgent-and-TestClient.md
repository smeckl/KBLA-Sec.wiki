This project has two major components: the server that runs on each host (CollectionAgent.exe) and a client that can be used for testing (TestClient.exe).  Both require the .NET 4.5 framework.  For development and testing purposes, the system can be run as described below.

The server can be run using the following command:

    collectionagent.exe <certificate_file> <local_port>

<certificate_file> is the host's certificate file created during [creation of a CollectionAgent SSL certificate.](https://github.com/smeckl/KBLA-Sec/wiki/Configuring-the-Digital-Certificates-for-Development-and-Testing).  <local_port> is the TCP port number you want the CollectionAgent to listen on.

The test client can be run using the following command:

    testclient.exe <port_number>

<port_number> is the TCP port that the CollectionAgent is listening on.  The CollectionAgentCA root certificate must be installed into the Trusted Root Certificate store of any computer that TestClient is run on so that the SSL connection can be established correctly.