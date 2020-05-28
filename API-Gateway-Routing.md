# API Gateway Routing

**Note**: This page is kept for reference in a discussion about a possible change. Please go to [Zowe Docs](https://docs.zowe.org/stable/getting-started/overview.html#api-mediation-layer) for more information about the API Mediation Layer including details on the key features, architecture, the different components and how to add new APIs to the Mediation Layer.

## Definitions

**Service** - A service provides one or more APIs. A service is identified
by its service ID (sometimes the term *service name* is used in the same
meaning). The default service ID is provided by service developer in the service configuration file. The service ID can be replaced with deployment environment specific name by the system administrator using additional configuration external to the service deployment unit (most often a jar or war file). Services are deployed using one or more service instances, which share the same service ID and implementation.

**URI** (**Uniform Resource Identifier)** is a string of characters used
to identify a resource. The same URI should always go to the same resource
without any need to other information (e.g. HTTP headers).

## APIML Basic Routing (Service ID and version-based)

`https://{gatewayHost}:{port}/api/v{majorVersion}/{serviceId}/{resource}`

**PROPOSED CHANGE:**
`https://{gatewayHost}:{port}/{serviceId}/api/v{majorVersion}/{resource}`

Example for z/OSMF (without version):

- z/OSMF direct URL: `https://ca32.ca.com:1443/zosmf/restjobs/1.0/...`
- Gateway URL: `https://ca3x.ca.com:10010/api/zosmfca32/restjobs/1.0/...`
- **PROPOSED CHANGE:** Gateway URL: `https://ca3x.ca.com:10010/zosmfca32/api/restjobs/1.0/...`

Basic routing is based on the service ID that is used to identify the
service. The specific instance is selected by the API gateway. The
response needs to be the same for all instances. This is the type of routing
that is expected by Eureka and Zuul.

The URI identifies the resource. It does not identify uniquely the
instance of the same service in the case when there multiple instances
that are providing the same service (i.e. service is running in HA
mode). Services of the same product that are providing different
resources (e.g. SYSVIEW on one system and SYSVIEW in a different
sysplex) cannot have the same service ID (the same URI cannot have two
different meanings). 

In addition to the basic Zuul routing, the Zowe API Gateway adds
support for versioning where a major version can be specified. The
gateway routes request only to an instance that provide the specified major
version of the API. 

The `/api/` prefix is used for REST APIs. There is also `/ui/`
prefix for web UIs and  `/ws/` for WebSockets.

Additional routings can be implemented using a Zuul Pre-filter.

![Basic Routing Diagram](images/Basic-Routing.png)

### Implementation Details

The service instances provide information about routing to the API
gateway via the Eureka metadata.

Example:

    metadata-map:
        routed-services:
            uiv1:
                gateway-url: "ui/v1"
                service-url: "/helloworld"
            apiv1:
                gateway-url: "api/v1"
                service-url: "/helloworld/v1"
            apiv2:
                gateway-url: "api/v2"
                service-url: "/helloworld/v2"

In this case, we have a service (service ID is `helloworldservice` - it is
not included in the routing metadata but in basic Eureka metadata) that
exposes:

-   UI - `https://gateway/ui/v1/helloworldservice` will be routed to the
    `https://hwServiceHost:port/helloworld/`
-   API major version 1
    - `https://gateway/api/v1/helloworldservice` will be routed to
    `https://hwServiceHost:port/helloworld/v1`
-   API major version 2
    - `https://gateway/api/v2/helloworldservice` will be routed
    to `https://hwServiceHost:port/helloworld/v2`

The _gateway-url_ is matched against the prefix of the URL path used at
the gateway `http://gateway/urlPath` where _urlPath_ is
`prefix/serviceId/resourcePath`. The service ID is used to find the
service host and port. The _service-url_ is used to prefix the
_resourcePath_ at the service host.

## Basic Routing (only service ID-based)

Same as the previous but the version part of the URL is not used. This is useful for services that handle
their versioning themselves with different granularity. An example of this is z/OSMF.

## PROPOSAL - Bare Zuul Service Routing

**(default behavior of Zuul by default but it is overridden in API gateway that uses the APIML basic routing defined above)**

`https://{gatewayHost}:{port}/{serviceId}/{resource}`


## PROPOSAL - Routing Based on API Location

**(not implemented yet)**

In this use case, there are several services providing the same API but
for a different target (e.g. SYSVIEW API running on different systems).
With basic routing, the API client needs to know service IDs of services
on different systems. In this case, it would be easier for API clients
to identify the service, not by its service ID but using the
location/target system (LPAR, Db2 subsystem, SYSPLEX, storage group,
etc.). It needs to be represented in the URI since the resource from one
target is not the same resource on another target (even if they have the
same name on the target - e.g. performance data from CA11 are not the
same as on CA31).

A service can opt-out from location-based routing. 

This type of routing can be implemented using a Zuul Pre-filter.

**URIs (draft - replace service ID by API ID and add IDs of service group and location):**

Drafts:

1. `https://{gatewayHost}:{port}/api/v{majorVersion}-{serviceGroupId}@{locationId}/{apiId}/{resource}`
2. `https://{gatewayHost}:{port}/api/v{majorVersion}-{serviceGroupId}/{apiId}/{resource}?{locationKey}={locationId}`

`{serviceGroupId}` - ID of the service group. A service group can be
shared by multiple services the have same purpose - e.g. production
services on various systems have serviceGroupId=prod.
The service group ID is set by Sherman during configuration of the
 REST API services.

`{apiId}` - ID of an API. It identifies uniquely an API. Multiple
services can implement the same API. Such services will have different
service IDs but the API will have same _apiId_.

`{locationKey}` - Name of the location key (for query parameter variant)
- e.g. `system`

`{locationId}` - Identifier of the location - the name of the locations
- e.g. the ID of the z/OS system


**Example:**

- Service group `prod` contain following services:

    - Service `casysviewca11` at location `system=ca11`
        - Contains API `casysview`
    - Service `casysviewca31` at location `system=ca31`
        - Contains API `casysview`

- Service group `dev` contain following services:
    - Service `casysviewca11dev` at location `system=ca11`
        - Contains API `casysview`

URLs:

- `https://{gatewayHost}:{port}/api/v1-prod@ca31/sysview/jes/jobs/JOB12345`
- `https://{gatewayHost}:{port}/api/v1@ca31/sysview/jes/jobs/JOB12345` (assuming the the `prod` is default group)
- `https://{gatewayHost}:{port}/api/v1-prod/sysview/jes/jobs/JOB12345?system=ca31`
- `https://{gatewayHost}:{port}/api/v1/apiId/...` (assuming default group and location)


**Usage:**

1.  The creator of the API service defines `apiId` and `locationKey` when
    the API is created.
2.  Sherman defines service groups when he configures the services by
    adding `serviceGroupId` and the `locationId` to the service metadata
    1.  Another option is to make it configurable in the API Catalog (UI
        or REST API)
    2.  A better option is to have it defined by the service but to
        exploit an externalized configuration for microservices (e.g.
        [Spring Cloud
        Config](https://cloud.spring.io/spring-cloud-config/)) to store
        the configuration in one place
    3.  Some services can be used for multiple locations and can provide
        (and update) this information at runtime
3.  If the API client is coded by Michelle:
    1.  Michelle can see service groups in the API catalog
    2.  Michelle uses the service group ID in the URL in the API client
        that she is coding 
4.  If the API client is provided by CA (e.g. some application that uses
    SYSVIEW REST API) and installed by Sherman:
    1.  Sherman can see service groups in the API catalog
    2.  Sherman uses the service group ID and provides it to the
        configuration of the API client

![Location-based Routing](images/Location-Based-Routing.png)


## PROPOSAL - Routing with Instance Affinity

*(not implemented yet, does not seem to be required soon since the will
be rarely multiple instances of the same service)*

If the same service is provided by two instances, it makes sometimes
sense that an API client talks to the same instance for performance
reasons (data can be cached just in one instance). The affinity would be
set by custom HTTP header `X-CA-Affinity-Token`. The instance needs to
provide their instance ID in response to the HTTP header in the
response, so the API client knows what the instance ID has returned the
result. It just a recommendation about what instance should be used, the
API gateway can choose another instance if the requested one is not
available or overloaded, and both instances need to be able to serve the
request (since REST APIs are stateless, there is no session state kept
just in a single instance).

Instance names are by default set to serviceName+someUniqueId (this is
the default of Spring Cloud).

**Usage:**

1.  No additional configuration of the services is needed but the client
    needs to support this type of routing
2.  API client calls the API service via the gateway
3.  The gateway chooses an instance of the service and calls it
4.  The gateway provides the instance ID of called API service in the
    response as an HTTP header
5.  The API client can read the instance ID and use it for the following
    request
6.  The gateway reads the instance ID from the header and uses it as a
    hint for routing

**Alternative Solution:**

The gateway will handle this transparently and will favor routing
request from the same client to the previously used instance. The
services can define if this type of routing makes sense for them, or if
it does not matter (e.g. it does not matter to ESM microservice). The
will be some complexity in achieving this in the current API Gateway
(based on Netflix Zuul) since it is stateless and this would introduce a
state into it that needs to be synchronized across gateway instances.

![Affinity Routing](images/Affinity-Routing.png)
