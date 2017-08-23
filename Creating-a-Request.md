# Intro
There are two ways in which you can create a request.
1. Using the ProxyRequestBuilder class (easiest)
1. Implementing the IProxyRequest<TRequestDto, TResponseDto> yourself (most configurable)

# Using the ProxyRequestBuilder
This is by far the easiest way to create requests. The ProxyRequestBuilder is a fluent driven builder class that allows you to structure your requests via it's fluent API.

```csharp
// If you have a request and response body
var proxyRequest = ProxyRequestBuilder<MyRequestDto, MyResponseDto>
                    .CreateBuilder("https://www.this.is/a/base/url/api", HttpRequestMethod.Get)
                    .AppendToRoute($"TheApiControllerName")
                    .Authorization("Basic", "Username:Password")
                    .Accept("application/json")
                    .AddHeader("x-customHeader", "some custom header value")
                    .AddPathArguments("arg1", "arg2")
                    .AddQueryParameter("queryParam1", "value")
                    .SetRequestDto(new MyRequestDto())
                    .Build();

/*
    The request will look like:
        URI: https://www.this.is/a/base/url/api/TheApiControllerName/arg1/arg2?queryParam1=value
        Body: // JSON object representing the MyRequestDto object
        Headers:
            Authorization: Basic Username:Password
            Accept: application/json
            x-customHeader: some custom header value
            Method: GET
*/

// If you only have a response body
var proxyRequest = ProxyRequestBuilder<MyResponseDto>
                    .CreateBuilder("https://www.this.is/a/base/url/api", HttpRequestMethod.Get)
                    .AppendToRoute($"TheApiControllerName")
                    .Authorization("Basic", "Username:Password")
                    .Accept("application/json")
                    .AddHeader("x-customHeader", "some custom header value")
                    .AddPathArguments("arg1", "arg2")
                    .AddQueryParameter("queryParam1", "value")
                    .Build();

/*
    The request will look like:
        URI: https://www.this.is/a/base/url/api/TheApiControllerName/arg1/arg2?queryParam1=value
        Headers:
            Authorization: Basic Username:Password
            Accept: application/json
            x-customHeader: some custom header value
            Method: GET
*/

// If you only have a request body
var proxyRequest = ProxyRequestBuilder<MyRequestDto, Missing>
                    .CreateBuilder("https://www.this.is/a/base/url/api", HttpRequestMethod.Get)
                    .AppendToRoute($"TheApiControllerName")
                    .Authorization("Basic", "Username:Password")
                    .Accept("application/json")
                    .AddHeader("x-customHeader", "some custom header value")
                    .AddPathArguments("arg1", "arg2")
                    .AddQueryParameter("queryParam1", "value")
                    .SetRequestDto(new MyRequestDto())
                    .Build();

/*
    The request will look like:
        URI: https://www.this.is/a/base/url/api/TheApiControllerName/arg1/arg2?queryParam1=value
        Body: // JSON object representing the MyRequestDto object
        Headers:
            Authorization: Basic Username:Password
            Accept: application/json
            x-customHeader: some custom header value
            Method: GET
*/

// If you have no request or response body
var proxyRequest = ProxyRequestBuilder
                    .CreateBuilder("https://www.this.is/a/base/url/api", HttpRequestMethod.Get)
                    .AppendToRoute($"TheApiControllerName")
                    .Authorization("Basic", "Username:Password")
                    .Accept("application/json")
                    .AddHeader("x-customHeader", "some custom header value")
                    .AddPathArguments("arg1", "arg2")
                    .AddQueryParameter("queryParam1", "value")
                    .Build();

/*
    The request will look like:
        URI: https://www.this.is/a/base/url/api/TheApiControllerName/arg1/arg2?queryParam1=value
        Headers:
            Authorization: Basic Username:Password
            Accept: application/json
            x-customHeader: some custom header value
            Method: GET
*/
```

# Implementing IProxyRequest<TRequestDto, TResponseDto> yourself
This is the most configurable option as you can implement the interface in any way you'd like. What do you mean most configurable? Well, I'm glad you asked! One cool idea with implementing your own requests is that you could implement the basic aspects of the request that may always be the same (e.g. the base uri and headers) and leave the dynamic parts (e.g. the path arguemtns, query parameters) to the class. Heck, you could even go full overboard and inject the requests using your Dependency Injection framework! Shall we look at an example?

```csharp
public class MyRequestDto
{
    // Stuff
}

public class MyResponseDto
{
    // Stuff
}

public class MyProxyGetRequest : IProxyRequest<MyRequestDto, MyResponseDto>
{
    public IDictionary<string, IEnumerable<string>> Headers { get; set; }
    public HttpRequestMethod HttpRequestMethod { get; set; }
    public MyRequestDto RequestDto { get; set; }
    public Uri RequestUri { get; set; }

    public MyProxyGetRequest(string arg1, string arg2, string queryParam1Value, MyRequestDto requestDto)
    {
        // You can insert any logic you would like to build up the request!
        this.RequestUri = new Uri($"https://www.this.is/a/base/url/api/TheApiControllerName/{arg1}/{arg2}?queryParam={queryParam1Value}");
        this.HttpRequestMethod = HttpRequestMethod.Get;
        this.RequestDto = requestDto;
        this.Headers = new Dictionary<string, IEnumerable<string>>
        {
            { "Accept", new[] { "application/json" } }
        };
    }
}

public class ProxyDemo
{
    public async Task DemoMethod()
    {
        var proxy = new Proxy();
        var requestDto = new MyRequestDto();
        var request = new MyProxyGetRequest("arg1", "arg2", "queryParam1Value", requestDto);

        var proxyResponse = await proxy.InvokeAsync(request);
    }
}
```

But, what if I don't have a RequestDto or a ResponseDto?! Not a problem! The simple solution is to use the System.Reflection.Missing class in place of the TRequestDto and/or the TResponseDto. Like this:

```csharp
public class MyProxyGetRequest : IProxyRequest<Missing, Missing>
{
    public IDictionary<string, IEnumerable<string>> Headers { get; set; }
    public HttpRequestMethod HttpRequestMethod { get; set; }
    public Missing RequestDto { get; set; }
    public Uri RequestUri { get; set; }

    public MyProxyGetRequest(string arg1, string arg2, string queryParam1Value)
    {
        // You can insert any logic you would like to build up the request!
        this.RequestUri = new Uri($"https://www.this.is/a/base/url/api/TheApiControllerName/{arg1}/{arg2}?queryParam={queryParam1Value}");
        this.HttpRequestMethod = HttpRequestMethod.Get;
        this.Headers = new Dictionary<string, IEnumerable<string>>
        {
            { "Accept", new[] { "application/json" } }
        };
    }
}

public class ProxyDemo
{
    public async Task DemoMethod()
    {
        var proxy = new Proxy();
        var request = new MyProxyGetRequest("arg1", "arg2", "queryParam1Value");

        var proxyResponse = await proxy.InvokeAsync(request);
    }
}
```