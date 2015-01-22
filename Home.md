Leaps
=====

This is the wiki for Leaps, the documentation is obviously a work in progress but should roughly follow reality as it changes.

For a brief run down of what Leaps is and how it works then stay on this page. For more details and code examples visit your section of interest here:

- [[Web browser clients|Clients]]
- [[Leaps service|Service]]
- [[Configuration file|Configuration]]
- [[Example deployments|Examples]]

##What is leaps?

Leaps is a service for hosting collaborative, live web editors for text documents that can be shared by multiple users. The library uses a method called operational transforms to allow multiple people to contribute and view each others changes simultaneously in real time whilst ensuring that each user also has the same content.

Leaps looks a bit like this:

[[images/leapsdemo.png]]

Leaps is ready to be deployed as a service, or alternatively you can use it as a library and write your own personalised service around it. The client is designed to be simple enough to drop into an existing website with ease, but also to be highly customizable when required.

##Why use leaps?

There are a few existing open source libraries and services for hosting collaborative documents, the most popular being share.js, written in nodejs. Leaps exists as an attempt to further improve on these designs, to simplify deployment, to improve performance and to be easily supported with new features.

Leaps is currently being developed by one person (Ashley Jeffs), in his spare time. Any contributions/support from the community is greatly welcomed.
