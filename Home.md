Trackers Project REST API description:

Suppose you deploy the `trackers.war` in `locahost:8080`, then the REST APIs are:

> JSON format is used if not explicit declared.

* GET "http://localhost:8080/trackers/api/"
* * List all products

* GET "http://localhost:8080/trackers/api/p/XXX"
* * Get a single proudct: `XXX`

* GET "http://localhost:8080/trackers/api/p/vers/XXX"
* * Get versions list of product: `XXX`