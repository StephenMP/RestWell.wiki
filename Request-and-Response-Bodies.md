RequestDto and ResponseDto refer to the Request Body and Response Body. The reason in which it is specified as a DTO is in reference to Data Transfer Object. This is a POCO (Plain Old C Object) where the class consists of ONLY properties with a get and set. For example:

```csharp
public class MyPoco
{
    public string Message { get; set; }
    public int Id { get; set; }
}
```

DTOs are a fantastic way to transfer data across layers of an application. That's why in RestWell, we refer to the objects that represent the request and response bodies as DTOs.

You can create your DTOs to match one-for-one with the body and allow the framework to auto-magically know how to serialize and deserialize your DTO.

If complete utter control is your thing, no problem. You can mark up your request with Newtonsoft.Json annotations to better describe how to serialize/deserialize the request/response body into it's corresponding DTO.