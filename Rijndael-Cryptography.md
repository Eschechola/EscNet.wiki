<p>Here's an example of how to use the Rijndael encryption algorithm using the ESCHENet micro framework</p>
<p><strong>OBS: </strong><em>The cryptographic key must be a minimum of 16 characters and a maximum of 32.</em></p>

<pre>
string encryptionKey = "encryption_key";
var rijndael = new RijndaelCrypto(encryptionKey);
</pre>

<br><br>

<p>Now to encrypt the phrase use</p>

<pre>
string encryptedPhrase = rijndael.Encrypt("phrase to be encrypted");
</pre>

<br><br>

<p>And to decrypt the phrase use</p>

<pre>
string decryptedPhrase = rijndael.Decrypt("phrase to be decrypted");
</pre>

<br><br>

<br>

<p align="center">2020 &copy;</p>

<br>