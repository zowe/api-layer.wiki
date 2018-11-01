# Externalizing Java Code Configuration in APIML

Java applications that are using Spring Boot have configuration their configuration in the `application.yml` and/or `bootstrap.yml` files. These files are packaged in the JAR file so the user cannot change them.

There are various ways how these values can be overridden in Spring Boot (external YML file, environment variables, Java System properties). For APIML Java applications, **Java System properties** were chosen.

Java System properties are defined using `-D` options for Java. Java System properties can override any configuration. 

### Zowe APIML

The values for Java System properties are set in the shell scripts that are in the Zowe packaging directory at:
https://github.com/gizafoundation/api-layer/tree/master/zowe-install/src/main/resources/scripts

The Zowe installation script put the correct values to the Java System properties from the installation YAML file (see https://zowe.github.io/docs-site/user-guide/install-zos.html#installing-the-zowe-runtime-on-z-os).

### What Needs to be Externalized

1. Everything that needs to be provided by end-user for his/hers environment to make our code working (this is implicit and does not need to be specifically mentioned in acceptance criteria)
2. Settings that are listed in acceptance criteria of the user stories

### Steps to Externalize an Existing Application Properties

Let's assume that we would like to externalize `server.port` of `gateway-service`.

This property already exists and is used by the web server in Spring Boot application. The simplest way is to set it by the `-D` option.

#### Zowe 

1. Open [api-mediation-start-gateway-template.sh](https://github.com/gizafoundation/api-layer/blob/master/zowe-install/src/main/resources/scripts/api-mediation-start-gateway-template.sh)

2. Add `-Dapiml.service.port=**GATEWAY_PORT**` to the list of Java arguments

3. Update https://github.com/zowe/zowe-install-packaging/blob/master/install/zowe-install.yaml

4. Update the parser https://github.com/zowe/zowe-install-packaging/blob/master/scripts/zowe-parse-yaml.sh 
   
5. Update https://github.com/zowe/zowe-install-packaging/blob/master/scripts/zowe-api-mediation-configure.sh


### Guidelines

- Standard Java and Spring properties like `server.ssl.protocol` or `spring.output.ansi.enabled` should be set directly (not wrapped into new APIML properties):
   - If they do not need to be changed by user, then in `application.yml` 
   - If they need to be externalized then by `-Dserver.ssl.protocol=**variable**` the start template

- Properties that are used on multiple places and are expected to be set by users can be wrapped into a single `apiml.` property

- The settings that are added by the APIML are defined by:
   - The prefix of the property is `apiml.`
   - The properties that are common to all APIML internal services are prefixed with  `apiml.service.`
   - The properties that are specific to one APIML service should be prefixed with `apiml.{service-name}.` where `{service-name}` is for example `gateway`, `discovery`... It should be same as the service ID of the service
   - A property in `application.yml` with a default (if there is a good default, otherwise it is not defined in `application.yml`)
   - If they need to be externalized then by `-apiml.service.port=**variable**` the start template


### Example for API gateway

#### gateway-service/src/main/resources/application.yml

```yaml

apiml:
    # The `apiml` node contains API Mediation Layer specific configuration
    service:
        # The `apiml.service` node contains information required by any APIML service
        id: gateway  # Service ID of this service. It is fixed for APIML API Gateway
        hostname: localhost  # Hostname that is advertised in Eureka. Default is valid only for localhost
        port: 10011  # Default port name for discovery service
        ...
    gateway:
        # The `apiml.gateway` node contains gateway-service only configuration
        timeoutMillis: 30000  # Userid that Eureka server will use to check authentication of its clients (other services)

spring:
    application:
        name: ${apiml.service.id}
    cloud:
        client:
            hostname: ${apiml.service.hostname}
            ipAddress: ${apiml.service.ipAddress}
    ...            

server:
    address: ${apiml.service.ipAddress}
    port: ${apiml.service.port}
    ssl:
        enabled: true
        protocol: TLSv1.2
        ciphers: TLS_RSA_WITH_AES_128_CBC_SHA...
        keyStoreType: PKCS12
    ...        
```            


