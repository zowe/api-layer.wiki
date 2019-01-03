### Base URL
 
REST APIs have a _base URL_ to which the endpoint paths are appended. The base URL is defined by _scheme_, _host_, and _basePath_.

The base URL is a URL prefix that is different for different instances of the service or when the service is accessed via the API gateway.

The endpoint paths are relative path that follow the documentation of the REST API.

#### Examples

##### URL to a service without API gateway
```
http://ca11.ca.com:19876/fileMasterPlus/api/v1/mvs/dataSets/test/ping
\_____/\_______________/\____________________/\_____________________/
scheme       host             basePath             endpointPath
\____________________________________________/
                 baseUrl
```

##### URL to a service via API gateway

```
https://ca3x.ca.com:10310/api/v1/cafilemasterplus/mvs/dataSets/test/ping
\______/\_______________/\______________________/\_____________________/
scheme       host             basePath             endpointPath
                          \_/ \/\______________/
                           t  v    serviceId 

\_______________________________________________/
                 baseUrl

```

### Resources

- https://swagger.io/docs/specification/2-0/api-host-and-base-path/
