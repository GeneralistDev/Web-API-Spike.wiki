# Creating Basic Routes

## GET request (sync)
```
#!csharp
[HttpGet]
public IHttpActionResult GetFoo()
{
    return Ok("Foo");
}
```

## GET request (async)
```
#!csharp
[HttpGet]
public async Task<IHttpActionResult> GetFoo()
{
    var foo = await Something();
    return Ok(foo);
}
```