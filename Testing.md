Testing is extremely important and was at the forefront of the design of RestWell. Nothing is harder to test than an integration with a third party (or even your own) APIs. I mean, how could you possibly force the API to return results in a way for you to test?!

That's why we wanted RestWell to be mockable and as simple as possible to mock to take the frustration of this integration layer out! Plus, combined with Dependency Injection and testing is as simple as simple can get (example uses Moq framework and XUnit):

```csharp
public class CoolClassThatUsesProxy
{
    private readonly IProxy proxy;

    public CoolClassThatUsesProxy(IProxy proxy)
    {
        this.proxy = proxy;
    }

    public async Task<string> MethodThatUsesProxy()
    {
        var proxyRequest = // Logic to setup an IProxyRequest;
        var proxyResponse = await this.proxy.InvokeAsync(proxyRequest);

        if(proxyResponse.IsSuccessfulStatusCode)
        {
            // Assuming the TResponseDto is a string
            return proxyResponse.ResponseDto;
        }
    }
}

public class CoolClassThatTestsThatOtherClass
{
    [Fact]
    public async Task Test()
    {
        var mockedProxyResponse = new ProxyResponse<Missing>();
        mockedProxyResponse.IsSuccessfulStatusCode = true;
        mockedProxyResponse.ResponseDto = "Hello World"

        var mockedProxy = new Mock<IProxy>();
        mockedProxy.Setup(proxy => proxy.InvokeAsync<It.IsAny<IProxyRequest<Missing, string>>>).Returns(Task.FromResult(mockedProxyResponse));

        var proxy = mockedProxy.Object;
        var coolClassThatUsesProxy = new CoolClassThatUsesProxy(proxy);
        var result = await coolClassThatUsesProxy.MethodThatUsesProxy();

        Assert.Equal("Hello World", result);
    }
}
```