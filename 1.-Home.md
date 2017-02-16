If you want to create a REST service in Dirigible, you will need aRESTme. It will enable you to configure HTTP endpoints and handlers that will service them without all the boilerplate around this. It comes in two separate, related modules. The `arestme/http` module enables you to design any kind of HTTP services. The `arestme/data_service` builds on `arestme/http` to aid you in producing data-oriented services compliant with a standard protocol similar to OData.

## Modules
### arestme/http
The key component in arestme is the [`http`](https://github.com/dirigiblelabs/arestme/blob/master/arestme/ScriptingServices/arestme/http.js) module (`arestme/http`). It provides all the basic functionality to create HTTP services however you like to design them. 

**Example**: To serve `GET` requests to `/services/js/myservice.js` resource and receive response with HTTP status code 200 and body payload `"OK"`, create a `myservice.js` file in a project's ScriptingServices section with the following contents:
<pre>
require('arestme/http').get()
.addResourceHandler("","get", function(ctx, io){
    io.response.println('OK');
}).service();
</pre>
Sending a `GET` request to `<host>/services/js/myservice.js` now will return HTTP code `200` and body content `"OK"`. The dirigible console will also read something like this:

`[arestme/HttpController] Serving request for resource [myservice.js], Verb[GET], Content-Type[], Accept["text/html", "application/xhtml+xml", "application/xml", "image/webp", "*/*"] finished`

For full description of the capabilities of the module and reference how to use it refer to [HttpController wiki page](https://github.com/dirigiblelabs/arestme/wiki/2.-HttpController)

#### API
* `get(oConfig)`

    Factory method for new HttpController instances.
    - `oConfig` Object

      (_optional_) This controller instance configuration for resource handlers. See `HttpController#addResourceHandlers` parameter specification for schema and description.

      _Returns_: a new HttpController instance

      _Example_: `var http = require("arestme/http").get();`
* `HttpController`

    The constructor function of the HttpController class, implementing an HTTP service that handles the requests it has been configured for. The module exposes the class in case it is needed for extensions, for example for more specific protocols than HTTP, such as `DataService` in `arestme/data_service` module. For details refer to the HttpController API.

    _Example_: New HttpController instance (same as invoking `get` as described above)
    <pre>
    var HttpController = require("arestme/http").HttpController;
    var http = new HttpController();             
    </pre>

### arestme/data_service
[`data_service`](https://github.com/dirigiblelabs/arestme/blob/master/arestme/ScriptingServices/arestme/data_service.js) (`arestme/data_service`) leverages `http` and introduces bindings between certain HTTP requests and data access objects with functions that can handle them. It introduces a standard protocol and design for a data service and removes the boilerplate around creating one. 
Think of it somewhat as of the distant cousin of OData.