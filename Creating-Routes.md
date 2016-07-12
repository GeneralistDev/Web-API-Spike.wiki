# Creating Basic Routes

## GET request (sync)
```
[HttpGet]
public IHttpActionResult GetFoo()
{
    return Ok("Foo");
}
```

## GET request (async)
```
[HttpGet]
public async Task<IHttpActionResult> GetFoo()
{
    var foo = await Something();
    return Ok(foo);
}
```