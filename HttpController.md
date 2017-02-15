HttpController is the core class in aRESTme. 

Each HttpController has a `service` method that will service the HTTP request to the JS scripting service where it was used. Use at most one controller and service method invocation per scripting service.

When the `service` method handles an HTTP request, it tries to match it to a request specification among those configured for it. Should there be a match, it will invoke the configured handler with arguments the context of the request (including any resolved path variables) and an `io` object that is a shortcut to the current `request` and `response` objects.