PPM is not tied to usage with any of the implemented frameworks or even any framework. 
Instead, you can provide your own bootstrap and/or bridge adapters as long as your application has any means of HTTP request/response abstraction.

The bridge is responsible for initialising the bootstrap as well as accepting server requests and passing them on to your application. The bootstrap is responsible for starting and initialising your application.

For this example, we will build a custom bridge and bootstrap, though you may find that one of the existing bridges works just fine (such as Symfony's `HttpKernel`), in which case you may only need to write the bootstrap.

### MyBridge.php

```php
<?php

namespace MyApp;

use Psr\Http\Message\ServerRequestInterface;
use PHPPM\Bridges\BridgeInterface;

class MyBridge implements BridgeInterface
{
    use \PHPPM\Bridges\BootstrapTrait;

    public function bootstrap($appBootstrap, $appenv, $debug)
    {
        $this->bootstrapApplicationEnvironment($appBootstrap, $appenv, $debug);
    }

    public function handle(ServerRequestInterface $request)
    {
        return $this->middleware->handle($request);
    }
}
```

In the real world, you will likely want to do some checks to confirm that the middleware is initialized correctly and that the response returned from the middleware `handle` conforms to `Psr\Http\Message\ResponseInterface`. You may also want to do any pre- or post-processing that will be common to any bootstrap using this bridge. See [php-pm-httpkernel](https://github.com/php-pm/php-pm-httpkernel/blob/master/Bridges/HttpKernel.php) for a more complete example.

### MyBootstrap.php

```php
<?php

namespace MyApp;

use PHPPM\Bootstraps\ApplicationEnvironmentAwareInterface;
use Psr\Http\Message\ServerRequestInterface;
use RingCentral\Psr7\Response;

class MyBootstrap implements ApplicationEnvironmentAwareInterface
{
    public function __construct()
    {
        // Application bootstrapping code goes here
    }

    public function initialize($appenv, $debug)
    {
        // Environment-aware bootstrapping happens here.
    }
}
```

In your own code, you will want to run your application-specific setup here as well as process the request and return the response. See [php-pm-httpkernel/Bootstraps](https://github.com/php-pm/php-pm-httpkernel/tree/master/Bootstraps) for some examples of bootstraps for particular frameworks.

### MyApp.php

Finally, your application might handle the incoming request like this:

```php
<?php

namespace MyApp;

use Psr\Http\Message\ServerRequestInterface;
use RingCentral\Psr7\Response;

class MyApp
{
    // ...

    public function handle(ServerRequestInterface $request)
    {
        $response = new Response(200, [], 'Hello World');
        return $response;
    }
}
```

This code can be run from the command-line like this:

    ppm start --bridge="MyApp\\MyBridge" --bootstrap="MyApp\\MyBootstrap"