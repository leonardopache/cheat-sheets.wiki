[[Home]]

```sh
# Login to cloud Foundry Instance
cf login --sso

# Select Space target from the Organization
cf target [-o ORG] [-s SPACE]

# Go into the app's project directory
cd APP_NAME

# Deploy the application
cf push APP_NAME

# Restarts the application 
cf restart APP_NAME

# Restages the application
cf restage APP_NAME

# Scales an app process with a count number
cf scale APP_NAME --process pn -i [COUNT]

# Display the buildpacks available
cf buildpacks

```
### Logs
```
# Tail the log
cf logs APP_NAME

# Display recent logs and tasks
cf logs APP_NAME --recent

# get detailed information about your application
CF_TRACE=true cf app <APP_NAME>

# Filtering logs
cf logs APP_NAME | grep INFO
```
### Create SSH tunnel
```
cf logion --sso
cf target [-o ORG] [-s SPACE]
cf apps
cf env [APP-NAME] | grep \"uri\"\:\ \"postgres\:
cf ssh [APP-NAME] -L [LOCAL_PORT]:[INSTANCE_PSQL_HOST]:[INSTANCE_PSQL_PORT]

```
### Streaming direct into Instance
```
#copy heapdump from instance single command
cf ssh app-api-stage -i 1 -c "curl -s localhost:8080/actuator/heapdump" > local_heapdump.hprof

#copy heapdump from instance step by step
#A. call endpoint and create file inside the instance
cf ssh neptun-nst-api-prod -i 1 -c "curl -s -o heapdump.hprof localhost:8080/actuator/heapdump"

#B. copy from remote to local
cf ssh neptun-nst-api-prod -i 1 -c "cat heapdump.hprof" > local_heapdump.hprof

#C. cleanup file from instance container
cf ssh neptun-nst-api-prod -i 1 -c "rm heapdump.hprof"

```

### [WIP] Deploy app into CF
```
-- Login
cf logion --sso

cf target [-o ORG] [-s SPACE]

cf login --sso && cf target -o [ORG] -s [STAGE]

```
### Services
```
cf target -s [stage]
cf services
cf env [app-name]
cf delete-servicce SERVICE_INSTANCE -f(optional)

##### Unbind and bind services to application:
cf unbind-service app-name service-name
cf bind-service app-name service-name
cf restage [app-name]  # to ensure that env variables changes take effects

##### Create your service key to establish SSH access to your service instance
cf create-service-key MY-DB EXTERNAL-ACCESS-KEY
cf service-key MY-DB EXTERNAL-ACCESS-KEY

##### Create User provider service (https://cli.cloudfoundry.org/en-US/v6/create-user-provided-service.html)
(cf cups) cf create-user-provided-service SERVICE_INSTANCE -p '{"key1":"value1","key2":"value2"}'
cf service SERVICE_INSTANCE

```
### APP 
```
cf target -s [stage]
cf app [app-name]

cf start [app-name]
```
### Restoring 
```sh
# List deployed revisions for an app
cf app APP-NAME --guid
cf curl /v3/apps/GUID/revisions/deployed

# Retrieve a revision
cf curl /v3/revisions/GUID
# Roll back to a previous revision
cf curl v3/deployments \
    -X POST \
    -d '{
      "revision": {
        "guid": "REVISION-GUID"
      },
      "relationships": {
        "app": {
          "data": {
            "guid": "APP-GUID"
          }
        }
      }
    }'
```
### Curl
[API-CF](https://v3-apidocs.cloudfoundry.org/version/3.36.0/index.html)
```sh

```
### Network policy
```sh 

# To add a policy that allows direct network traffic from one app to another, run:
cf add-network-policy SOURCE-APP DESTINATION-APP -s DESTINATION-SPACE-NAME -o DESTINATION-ORG-NAME --protocol (tcp | udp) --port RANGE

# To list the all the policies in your space, run:
cf network-policies

# To list the policies for an app, run:
cf network-policies --source SOURCE-APP

# To remove a policy that allows direct network traffic from an app, run:
cf remove-network-policy SOURCE-APP DESTINATION-APP -s DESTINATION-SPACE-NAME -o DESTINATION-ORG-NAME --protocol PROTOCOL --port RANGE


```
### Internal container-to-container routes
Cloud Foundry apps can communicate with each other securely and directly over internal routes that never leave the platform. Apps running on Windows cells cannot use internal, container-to-container routes.
```sh
# To create an internal route, run:
cf map-route app apps.internal --hostname app

# To see the hostname mapped, run:
cf ssh app #entry container
(inside container)$ host app.apps.internal

# To resolve individual instances, prepend the index to the internal route.
(inside container)$ host 1.app.apps.internal

```

### APP ENV variables
```sh
# Show env variables
cf env APP_NAME

# Set an env variable for an app
cf set-env APP_NAME ENV_VAR_NAME ENV_VAR_VALUE
```