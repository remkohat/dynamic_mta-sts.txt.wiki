Server-wide dynamically created mta-sts.txt using PHP.

https://domain.tld/.well-known/mta-sts.txt

For Apache and Nginx.

<sup>(Based on Ubuntu 24.04 server, but should work on older versions and other distro's too)</sup>


***Why you ask?***

SMTP connections for email are more secure when the sending server supports MTA-STS and the receiving server has a MTA-STS policy in "enforced" mode.

Receiving mail: When you turn on MTA-STS for your domain, you request external mail servers to send messages to your domain only when the SMTP connection is both:
* Authenticated with a valid public certificate
* Encrypted with TLS 1.2 or higher

Mail servers that support MTA-STS will send messages to your domain only over connections that have both authentication and encryption.


**Table of contents**

[Features](https://github.com/remkohat/dynamic_mta-sts.txt/wiki/1.-Features)

[Requirements](https://github.com/remkohat/dynamic_mta-sts.txt/wiki/2.-Requirements)

[Installation](https://github.com/remkohat/dynamic_mta-sts.txt/wiki/3.-Installation)

[4. Important note!](https://github.com/remkohat/dynamic_mta-sts.txt/wiki/4.-Important-note!)

[Example](https://github.com/remkohat/dynamic_mta-sts.txt/wiki/5.-Example)
