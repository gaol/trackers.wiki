Trackers Project REST API description:

> JSON format is used if not explicit declared.

### Some Query APIs:
* GET "/trackers/api/"
   * List all products

* GET "trackers/api/p/{ProductName}"
   * Get a single proudct: `{ProductName}`
   * Like: `GET /trackers/api/p/EAP`

* GET "/trackers/api/p/vers/{ProductName}"
   * Get versions list of product: `{ProductName}`
   * Like: `GET /trackers/api/p/vers/EAP`

* GET "/trackers/api/pv/{ProductName}:{Version}"
   * Get a specific product version
   * Like: `GET /trackers/api/pv/EAP:6.2.4`

* GET "/trackers/api/a/{ProductName}:{Version}"
   * Get Artifacts list of a specific product version
   * Like: `GET /trackers/api/a/EAP:6.2.4`

* GET "/trackers/api/a/{groupId}:{artifactId}:{version}"
   * Get a specific artifact
   * Like: `GET /trackers/api/a/org.jboss.ironjacamar:ironjacamar-core:1.1.3.Final`

* GET "/trackers/api/c/{ComponentName}:{Version}"
   * Get a single component, component is a concept to be a collection of several artifacts.
   * Like: `GET /trackers/api/c/ironjacamar:1.1.3.Final`

* GET "/trackers/api/c/{groupId}:{artifactId}:{version}"
   * Guess the component of the artifact.
   * Like: `GET /trackers/api/c/org.jboss.ironjacamar:ironjacamar-core:1.1.3.Final`

### Some Update APIs(needs `tracker` role, use http basic authorization):

> NOTE: All operations are NOT undo-able, be careful !

* POST "/trackers/api/p"
   * Save or Update a Product, Needs JSON format of `Product` in data

* DELETE "/tracers/api/p/{ProductName}"
   * Remove a product by its name, it will delete associated product versions and the artifacts all together.
   * Like: `DELETE /trackers/api/p/EWP`

* DELETE "/trackers/api/pv/{ProductName}:{Version}"
   * Remove a specific product version, it will delete the associated artifacts all together.
   * Like: `DELETE /trackers/api/pv/EWP:5.2.0`

* PUT "/trackers/api/pv/{ProductName}/{versions}"
   * Add some versions to a product, it will fail if one of the versions are existed already.
   * Like: `PUT /trackers/api/pv/EWS/2.0.1,2.1.0`

* PUT "/trackers/api/a/{ProductName}:{Version}/{groupId}:{artifactId}:{version}"
   * Add an artifact to a specific product version
   * Like: `PUT /trackers/api/a/EAP:6.2.4/org.jboss.ironjacamar:ironjacamar-core:1.1.3.Final`

* PUT "/trackers/api/c"
   * Create or Update a Component, Needs JSON format of `Component` in data

* POST "/trackers/api/ab/{groupId}:{artifactId}:{version}?buildInfo=XXXX"