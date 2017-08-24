Configuring the proxy allows you to customize the proxy's behavior. For example, you can insert your own delegating handler into the request pipeline or set default request headers for every request!

In order to configure the proxy, you need to create an IProxyConfiguration implementation. RestWell has an implementation provided out of the box which can be built up using the ProxyConfigurationBuilder class:

```csharp
public class MyDelegatingHandler() : DelegatingHandler
{
        protected async override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
        {
            request.Headers.Add("x-customHeader", "Custome header value");

            return await base.SendAsync(request, cancellationToken);
        }
}

public class ProxyConfigurationDemo
{
    public void DemoMethod()
    {
        var proxyConfiguration = ProxyConfigurationBuilder
                                    .CreateBuilder()
                                    .AddDelegatingHandlers(new MyDelegatingHandler())
                                    .UseDefaultAuthorizationHeader(new AuthenticationHeaderValue("Basic", "Username:Password"))
                                    .UseDefaultAcceptHeader(new MediaTypeWithQualityHeaderValue("application/json"))
                                    .Build();

        var proxy = new Proxy(proxyConfiguration);
    }
}
```