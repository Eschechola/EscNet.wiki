<p>Here's an example of how to use the IP Requests in <strong>ASP .NET Core</strong> using the ESCHENet micro framework</p>

<br>

<p>to get the IP of the received request first we need to register the dependency injection of our http context in our <strong>Startup.cs</strong> file, then in the <strong>ConfigureServices</strong> method add the following code snippet</p>

<pre>
services.AddTransient&lt;IHttpContextAccessor, HttpContextAccessor&gt;();
</pre>

<br><br>

<p>After registering the dependency, we only need to use the following code to be able to get the IP of the request</p>

<pre>
public class ExampleController : ControllerBase
{
    private readonly IHttpContextAcessor _httpContextAcessor;

    public ExampleController(IHttpContextAcessor httpContextAcessor)
    {
         _httpContextAcessor = httpContextAcessor;
    }
    

    [Route("/get-ip")]
    public IActionResult IP()
    {
        var ip = new IP(_httpContextAcessor).GetRequestIp();
        return Ok($"Your ip is: {ip}");
    }
}
</pre>

<br><br>

<br>

<p align="center">2020 &copy;</p>

<br>