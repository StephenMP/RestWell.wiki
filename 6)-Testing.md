**Note:** Examples use XUnit testing framework and Moq mocking framework

Testing is extremely important and was at the forefront of the design of RestWell. Nothing is harder to test than an integration with a third party (or even your own) APIs. I mean, how could you possibly force the API to return results in a way for you to test?!

That's why we wanted RestWell to be as simple to test as possible in order to take the frustration of testing this integration layer out! Plus, combined with Dependency Injection testing is as simple as simple can get.

There are two ways you can create tests around RestWell. The first is using RestWell's TestProxy class. This is a class which implements IProxy and provides a very simple way to mock requests and their responses. Let's take a look:

```csharp
public class ClassThatUsesIProxy
{
    private IProxy proxy;

    public ClassThatUsesIProxy(IProxy proxy)
    {
        this.proxy = proxy;
    }

    // TResponseDto should be replaced with your actual response DTO type
    public async Task<IProxyResponse<TResponseDto>> MethodThatUsesProxy()
    {
        var proxyRequest = // Build a proxy request to mock
    }
}

public class TestClass
{
    private async Task Test()
    {
        var mockedProxyRequest = // Build a proxy request to mock
        var mockedProxyResponse = // Build a proxy response to return for the above mockedProxyRequest
        var proxy = new TestProxy();

        // Return the proxy response if the specific request is invoked
        proxy.WhenIReceiveThisRequest(mockedProxyRequest)
             .ThenIShouldReturnThisResponse(mockedProxyResponse);

        var classThatUsesIProxy = new ClassThatUsesIProxy(proxy);
        
        // proxyResponse should be equal to mockedProxyResponse
        var proxyResponse = await classThatUsesIProxy.MethodThatUsesProxy();

        // Return the proxy response if any request of this type is seen
        // Note: This trumps any previous configuration using WhenIReceiveThisRequest(...)
        // Note: TRequestDto and TResponseDto should be replaced with your actual types
        proxy.WhenIReceiveAnyRequest<TRequestDto, TResponseDto>()
             .ThenIShouldReturnThisResponse(mockedProxyResponse);

        // proxyResponse should be equal to mockedProxyResponse
        proxyResponse = await classThatUsesIProxy.MethodThatUsesProxy();
    }
}
```

If using a mocking framework is more your thing, no problem!

```csharp
public class ClassThatUsesIProxy
{
    private IProxy proxy;

    public ClassThatUsesIProxy(IProxy proxy)
    {
        this.proxy = proxy;
    }

    // TResponseDto should be replaced with your actual response DTO type
    public async Task<IProxyResponse<TResponseDto>> MethodThatUsesProxy()
    {
        var proxyRequest = // Build a proxy request to mock
    }
}

public class CoolClassThatTestsThatOtherClass
{
    [Fact]
    public async Task Test()
    {
        var mockedProxyResponse = new ProxyResponse<string>();
        mockedProxyResponse.IsSuccessfulStatusCode = true;
        mockedProxyResponse.ResponseDto = "Hello World"

        var mockedProxy = new Mock<IProxy>();
        mockedProxy.Setup(proxy => proxy.InvokeAsync<It.IsAny<IProxyRequest<Missing, string>>>).Returns(Task.FromResult(mockedProxyResponse));

        var proxy = mockedProxy.Object;
        var classThatUsesIProxy= new ClassThatUsesIProxy(proxy);
        var result = await classThatUsesIProxy.MethodThatUsesProxy();

        Assert.Equal("Hello World", result);
    }
}
```