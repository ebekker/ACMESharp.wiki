I was excited when I first learned of the Let's Encrypt project over a year ago, simply because of the prospect of free certs for my own personal use and in some of my work scenarios, just as I have heard from others.  But when I first dug into the underpinnings that would eventually make the project possible, namely the ACME protocol, I started to dream.

In today's technological world there are many applications of PKI and indeed it is a necessary part of just about anything has to do with anything about computers and the Internet.  From Web sites that support authentication, commerce and access to sensitive data, to messaging systems -- everything from email to IM, to *bulk messaging*.  From directory services to file sharing, wherever there is a need to guarantee privacy, authenticity and identity, the public-key infrastructure model is the de facto approach, and certificates are the central component, and certificate authorities, server and their clients are the principal actors.

So it is so amazing to me that after all this time, the way in which we manage our interaction between CAs and their consumers and the exchange of certificates between these parties is so non-standard and varied and for the most part, still very manual.

The ACME protocol can change all that.

In its wisdom, the LE organization conceived of a standard mechanism to facilitate automation of the request, authorization and exchange of PKI certificates.  Indeed, the ACME protocol is a necessity to make the idea of the LE project viable.  The need to support a secure mechanism to prove ownership of a domain name and to request and exchange an issued certificate for that domain, without any human intervention on the part of the CA, and quite possibly on the part of the client, is what makes the economics of a free CA service work.

But the ACME protocol is also designed for extensibility, and we can use that to 

## The Out-Of-Band Challenge Type

I propose introducing a