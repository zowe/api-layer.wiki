_[Zowe Docs](https://docs.zowe.org/stable/extend/extend-apiml/onboard-overview.html) is the preferred source of information. The below text is outdated and not maitained._

# API Mediation Layer

The APIML platform architecture is an expression of the mediated microservices architecture pattern.

As such, key elements of such an architecture are:

- a gateway layer to offer a highly-available single point of entry to an ecosystem of microservices - this offers a number of affordances such as hiding complexity from APIML consumers, facilitating transparent scaling, recycling, and upgrading of services, among other things

- an origin service discovery mechanism that makes the discovery of new services and the publishing of their respect endpoints and URI routes via the gateway dynamic

![APIML Components](images/APIML-Components.png)

## API Gateway

The microservices comprising our APIML service ecosystem will sit behind a reverse proxy. APIML clients of all stripes will interact with our APIML Gateway layer (reverse proxy), and that layer will forward API requests to the appropriate service sitting behind it.

> API gateways do provide utility in dealing with some specific concerns - such as authentication and rate limiting (in our plan) - but any domain smarts should live in applications or services." https://www.thoughtworks.com/radar/platforms/overambitious-api-gateways

The gateway is build using Netflix Zuul, Spring Boot, and Spring Cloud.

### URI Format for APIs

`https://{gatewayHost}:{port}/api/v{majorVersion}/{serviceId}/{resourcePath} `

*Note:* {variable} denotes a variable (not a { or } in the URI)

The usage of `/api` is useful to differentiate different types of requests (`/api` for REST APIs, `/ws` for WebSockets, `/ui` for UI requests).

The _serviceId_ is the ID of the service as it is provided by the service to the discovery service. The _serviceId_ has to be unique. Same _serviceId_ can be shared by multiple instances of the same service running in HA mode.

_Uniform Resource Identifier (URI)_ is a string of characters used to identify a resource. Same URI should always go to the same resource without any need to other information (e.g. HTTP headers).

More details: [API Gateway Routing](API-Gateway-Routing)

### Affinity

The URI identifies the resource. It does not identify uniquely the instance of the same service in the case when there multiple instances that are providing the same service (i.e. service is running in HA mode). Services of the same product that are providing different resources (e.g. CA SYSVIEW on one system and CA SYSVIEW in a different sysplex) cannot have same service ID (the same URI cannot have two different meanings). If the same services is provided by two instances, it makes sometimes sense that a client talks to the same instance for performance reasons (data can be cached just on one instance). The affinity would be set by custom HTTP header `X-Zowe-Affinity-Token`. 

Other types of possible additional routing are described at API Gateway Routing.

### TLS/SSL 

This is enabled to the northbound edge of the Gateway (that is, TLS/SSL is terminated there) in the initial contribution.

The full HTTPS support including services authentication to the Discovery Service should done by the end of 2018.

### API Versioning

- Version of the API, not dependent on the product release (e.g. Endevor R16 can provide REST API v1 and v2, R17 v2 and v3)
- Two last major versions are supported (e.g v3 and v2 but not v1)
- API users are specifying only the major version in the URI (v1, v2...)
- Full version is used internally - `v{major}.{minor}.{patch}` - follows Semantic Versioning - http://semver.org/
- Major version - specified by the user of the API in the URI - increased only when backward incompatible change is introduced (it is rare because the REST APIs should be designed to allow extensibility)
- Minor version (internal) - not specified in the URI but the user should know what is it, important to display correct level of documentation. Increased when the API is extended with a new feature (if you use a new resource available in v1.2, the service has to provide at least v1.2, since the request fails on v1.1). If there are multiple instances of the services that have different minor versions, the service together will say that has the lowest minor version (e.g instance A provide v1.3 and v2.2, instance B was not yet upgraded and provides v1.2 and v2.1, then the service provides v1.2 and v2.1)
- Patch version (internal) - not specified in the URI, no difference in the API, used only when the API documentation is patched or a bug was fixed, but there is no change in the API
- More details in [API Catalog and Versioning](API-Catalog-and-Versioning) - describes the data model in the APIML ecosystem 
 
### Unversioned Services - NOT IMPLEMENTED

Some services that routed via the gateway are not using versioning or use different versioning (e.g. z/OSMF). CA services need to use versioning. If the backend service does not use versioning, the gateway will still use default "v1". But for z/OSMF the default "v1" would not make sense because the versioning is different. Such services will be accessed using this URL:

`https://{gatewayHost}:{port}/api/{serviceID}/{resource} `

### UI Gateway

It is provided by the same microservice as the API gateway. Its purpose is to be the single access point for the web UIs that is associated with a service. The UI clients (web browsers) will access the same host for both UI and REST API requests.

#### URL Format

`https://{gatewayHost}:{port}/ui/[v{version}/]{serviceId}/{path}`

## Discovery Service

It is a central point in the API Gateway infrastructure that accepts "announcements of REST services" and serves as a repository of active services. API discovery functions include:

Built using Eureka, Spring Cloud Netflix, and Spring Boot.

Backend microservices register with this service either directly as using Eureka 
client or indirectly via a Sidecar in the case of the non-Spring Boot application.

The Discovery Service provides an extension to the Eureka to allow definitions of APIs without adding support of APIML into their code by definitions in YAML format 
added to a _dropins_ folder.

## API Catalog

Spring Boot based microservice providing API Catalog REST API and UI.
Using Swagger UI for Swagger document visualization. 

More details: [API Catalog and Versioning](API-Catalog-and-Versioning)

## Hello World Service (Discoverable Client)

Sample service that provides REST API and works well with the APIML ecosystem.
Used for testing of API Gateway, Discovery Service, and API Catalog.

## Load Balancing

Load Balancing from the architecture/implementation perspective is a z/OS component that offers a single IP address as an APIML API entry, re-distributes the connection to the multiple available API gateways, and provides fail-over capabilities. Load Balancer might be also used to manage discovery services to allow single entry to the multiple instances.

