![Logo](docs/images/CraterDogLogo.png)

The web service interfaces that make up the Bali Nebula™ implement strict semantics to maintain consistency and security across all service access points. Not every resource belonging to every service implements all of the following HTTP method types, and will respond with a status 405, method not allowed, if an attempt is made to call an unsupported method. Otherwise, the semantics of each method type is as follows.

### HEAD Method
This method is used to check whether or not the resource specified in the URI currently exists. The response contains no body and the resulting status code maps to a boolean value:
 * Status 200 - the resource exists (maps to `true`)
 * Status 404 - the resource does not currently exist (maps to `false`)
 * Status 401 - the account making the request has **not** been authenticated and the resource, if it exists, does
not allow public access
 * Status 403 - the account making the request has been authenticated but is not allowed to access the resource (note, this leaks the existence of the resource to an **authenticated** account only)

### GET Method
This method returns the current state of the resource specified in the URI. If the resource does not exist
the response contains no body, otherwise the body contains the current state of the resource. The resulting
status code must be the same as if the same request was made using the HEAD method:
 * Status 200 - the resource exists (the body contains the current state of the resource)
 * Status 404 - the resource does not currently exist (there is no body in the response)
 * Status 401 - the account making the request has **not** been authenticated and the resource, if it exists, does
not allow public access
 * Status 403 - the account making the request has been authenticated but is not allowed to access the resource (note, this leaks the existence of the resource to an **authenticated** account only)

### POST Method
This method attempts to create the resource specified in the URI. If the resource already exists, a conflict
error status is returned, otherwise the resource is created using the state provided in the request body. In either case, there is no body in the response:
 * Status 201 - the resource has been created
 * Status 409 - the resource resource already exists or if it were created a constraint would be violated, so
the resource was not created
 * Status 401 - the account making the request has **not** been authenticated and is not allowed to create new
resources

### PUT Method
This method attempts to update the resource specified in the URI. If the resource does not yet exist it is created, otherwise the resource is updated using the new state provided in the request body. In either case,
there is no body in the response:
 * Status 201 - the resource has been created
 * Status 204 - the resource resource already exists and was updated
 * Status 401 - the account making the request has **not** been authenticated and is not allowed to update
resources
 * Status 403 - the account making the request has been authenticated but is not allowed to update the resource

### DELETE Method
This method attempts to delete the resource specified in the URI. If the resource does not exist, this method
does nothing, otherwise the deleted resource is returned in the body of the response:
 * Status 200 - the resource was successfully deleted (the body of the response contains the last state of the
deleted resource)
 * Status 404 - the resource does not currently exist (there is no body in the response)
 * Status 401 - the account making the request has **not** been authenticated and is not allowed to delete
resources
 * Status 403 - the account making the request has been authenticated but is not allowed to delete the resource

### Semantics
The following diagram shows the method semantics in three dimensions:
 * Whether or not the resource exists.
 * Whether or not the client has been authenticated.
 * Whether or not the desired resource allows access to the client.

![Logo](docs/images/HTTPWebServiceMethods.png)

