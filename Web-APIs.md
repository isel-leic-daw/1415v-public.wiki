# What Is a Web API?

A Web API is a programmatic interface to a system that is accessed via standard HTTP methods and headers. A Web API can be accessed by a variety of HTTP clients, including browsers and mobile devices. Web APIs can also benefit from the web infrastructure for concerns like caching and concurrency.


# Origins of Web APIs

In February 2000, Salesforce.com launched a new API that allowed customers to harness Salesforce capabilities directly within their applications.

Later that same year in November, eBay launched a new API that allowed developers to build ecommerce applications leveraging eBay’s infrastructure.

In the summer of 2005, ProgrammableWeb.com launched. Its goal was to be a one-stop shop for everything API related. It included a directory of public APIs (both SOAP and non-SOAP) containing 32 APIs, which was considerable growth from 2002.


# Paying Attention to the Web

The earliest Web APIs weren’t necessarily concerned with the underlying web architecture and its design constraints. This had ramifications such as the infamous Google Web Accelerator incident, which resulted in a loss of customer data and content.


# Guidelines for Web APIs

* Can be accessed from a range of clients (including browsers at minimum).
* Support standard HTTP methods.
* Support browser-friendly formats.
* Support browser-friendly authentication.

# Domain-Specific Media Types

In the previous chapter, we learned about the concept of media types. In addition to the general-purpose types we discussed, there are also domain-specific media types. These types carry rich application-specific semantics and are useful in particular for Web API development where there are rich system interactions rather than simple document transfer.

* application/json vs text/html vs text/vcard

# Media Type Profiles

Ligtweight mechanism to provide some kind of domain specific media type.

application/json; Profile=http://example.com/class/profile

Link: <http://example.com/class/prigle>; rel="profile"

This link contains documentation regarding the semanthics of the WebAPI

This document can be in any format, such as the emerging Application-Level Profile Semantics (ALPS) data format, which is designed specifically for this purpose.

* http://alps.io/spec/

# Multiple Representation of resources

A single resource can have multiple representations, each with a different media type.

* text/vcard vs image/png

The advantage of supporting multiple representations is to allow many different clients with different capabilities to interact with your API.


# API Styles

There are many different architectural styles for building Web APIs. By style we mean an approach for implementing an API over HTTP. A style is a set of common characteristics and constraints that permeate the design. Each style has trade-offs and benefits associated with it. The important thing to recognize is that the style is an application of HTTP; it is not HTTP.


## The Richardson Maturity Model

The Richardson Maturity Model (RMM) by Leonard Richardson introduces a framework for classifying APIs into different levels based on how well they take advantage of web technologies.

* **Level 0, RPC oriented** - A single URI and one HTTP method.
* **Level 1, Resource oriented** - Many URIs, one HTTP method.
* **Level 2, HTTP verbs** - Many URIs, each supporting multiple HTTP methods.
* **Level 3, Hypermedia** - Resources describe their own capabilities and interactions.

Check examples in the book.

# Hypermedia (RMM Level 3)

The last level in Richardson’s scale is hypermedia. Hypermedia are controls or affordances present in the response that clients use for interacting with related resources for transitioning the application to different states. Although RMM defines it as a strict level, that is a bit misleading. Hypermedia can be present in an API, even in an RPC-oriented one.

There are two primary categories of hypermedia affordances: links and forms. To see the role each plays, let’s look at HTML.

A link in a hypermedia API includes a minimum of two components:

* A URI to the related resource
* A rel that identifies the relationship between the linked resource and the current resource

## Measuring Hypermedia Affordances with H-Factors


Mike Amundsen has created a measurement called an H-factor designed to measure the level of hypermedia syupport within a media type. H-factors are divided into two groups with their own factors:

** Link support **

* [LE]Embedding links
* [LO]Outbound links
* [LT]Templated queries
* [LN]Nonidempotent updates
* [LI]Idempotent updates

** Control data support **

* [CR]Control data for read requests
* [CU]Control data for update requests
* [CM]Control data for interface methods
* [CL]Control data for links

H-factors are a useful way to compare and contrast the different types of hypermedia APIs that exist.

Check http://amundsen.com/hypermedia/hfactor/ to get examples.



----

Source: Chapter 2 of Designing Evolvable Web APIs with ASP.NET (http://chimera.labs.oreilly.com/books/1234000001708/ch02.html)

