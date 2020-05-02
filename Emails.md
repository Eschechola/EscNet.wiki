# Emails

<br>

<p>Here is an example of sending email using the ESCHENet micro framework</p>

<pre>
var email = new Email
{
    Receiver = "user.recipient@email.com",
    Subject = "Message subject",
    Body = "Message Body"
};

var sender = new EmailSender("myemail@email.com", "mypassword");
sender.SendEmail(email);
</pre>

<br><br>


<p>To enable HTML template in the message body, just use</p>

<pre>
sender.SendEmail(email, true); 

//or

sender.SendEmail(email, isHtml: true);
</pre>

<br><br>


<p>By default the framework sets <strong>Gmail SMTP</strong>, but you can switch to Outlook SMTP by passing an enum</p>

<pre>
var sender = new EmailSender("myemail@email.com", "mypassword", SmtpType.Outlook);
</pre>

<br><br>

<p>To set up an SMTP in addition to these use the following method</p>

<pre>
sender.SetSMTP("smtp.address.com");
</pre>

<br><br>

<p>By default, <strong>port 587 is already set</strong>, to change the port use the following value</p>

<pre>
sender.SetPort(PORT_NUMBER);
</pre>

<br><br>

<p>To add one or more emails to be attached as a copy, use the following method</p>

<pre>
sender.AddCopyEmail("copy@email.com");
</pre>

<br><br>

<p>And to remove a copy email, just use</p>

<pre>
sender.RemoveCopyEmail("copy@email.com");
</pre>

<br><br>

<br>

<p align="center">2020 &copy;</p>

<br>