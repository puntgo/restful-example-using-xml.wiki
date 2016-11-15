## ### ## Maven based jersey-java SOAP requests using Postman,ARC

We know it says Postman "REST" client, but that doesn't mean we can't use it for making SOAP requests. One can easily make any HTTP SOAP request using Postman by following these simple steps:

Give the SOAP endpoint as the URL. If you are using a WSDL, then give the path to the WSDL as the URL.URL for current project is: "http://localhost:8080/RestFulExampleViaPostman/rest/po_allocation/invokerules" Generic URL: http://localhost:port_number/project_name/rest/po_allocation/invokerules

Set the request method to POST.

Open the raw editor, and set the body type as "text/xml". in row editor,paste xml request into it.