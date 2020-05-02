<p>Here's an example of how to use Configuration Dependency using the ESCHENet micro framework</p>
<p><strong>OBS: </strong><em>before using the following example make sure you have inserted an <strong>appsettings.json</strong> file in your project</em></p>

<br>

<p>My file appsettings.json</p>
<pre>
{
    "Example Text" : "Here is my example text",
}

</pre>

<br>

<p>And the code to get this text</p>

<pre>
var configuration = SettingsInjection.Configuration;
string text = configuration["Example Text"];
</pre>

<br><br>

<br>

<p align="center">2020 &copy;</p>

<br>