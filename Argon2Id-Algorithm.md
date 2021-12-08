Here's an example of how to use the Sha1 algorithm cryptographic summary using the ESCNet micro framework

<p>First configure your dependency in your Startup.cs</p>

<pre>

var config = new Argon2Config = 
{
    Type = Argon2Type.DataIndependentAddressing,
    Version = Argon2Version.Nineteen,
    TimeCost = <TIME COST>,
    MemoryCost = <MEMORY COST>, 
    Lanes = <LANES>,
    Threads = Environment.ProcessorCount,
    Salt = Encoding.UTF8.GetBytes(<SALT>),
    HashLength = <HASH LENGHT>
}

services.AddArgon2IdHasher(config);

</pre>

<br><br>

<p>Now receive your dependency via constructor.</p>

<pre>

private readonly IArgon2IdHasher _argon2IdHasher;

public MyClass(IArgon2IdHasher argon2IdHasher){
    _argon2IdHasher= argon2IdHasher;
}

</pre>

<br><br>

<p>To generate Argon2Id Hash use:</p>

<pre>
_argon2IdHasher.Hash("YOUR TEXT HERE");
</pre>

<br><br>

<br>

<p align="center">2021 &copy;</p>

<br>