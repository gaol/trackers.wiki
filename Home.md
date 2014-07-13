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

* POST "/trackers/api/ab/{groupId}:{artifactId}:{version}"
   * Update build information about the artifact(s), groupId and version must be provided, if artifactId is null, then all artifacts with same groupId and version will be updated.
   * Needs post data: `buildInfo=build information`
   * Like: `POST /trackers/api/ab/org.jboss.ironjacamar::1.1.3.Final`, then with post data: `buildInfo=my build information`
   * In Linux curl tool, can be: `curl -X POST -d "buildInfo=my build information" http://localhost:8080/trackers/api/ab/org.jboss.ironjacamar::1.1.3.Final`

* POST "/trackers/api/ac/{groupId}:{artifactId}:{version}/{componentName}:{componentVersion}"
   * Update component of the artifact(s) to the specified one.
   * Like: `POST /trackers/api/ac/org.jboss.ironjacamar::1.1.3.Final/ironjacamar:1.1.3.Final`

* POST "/trackers/api/n/{type}-{id}"
   * Update note of the data entity with identifier: {id}. {type} can be: `ProductVersion` or `Artifact` only.
   * Needs post data: `note=XXX`
   * Like: `POST /trackers/api/n/Artifact-1`, then with post data: `note=my note`

* PUT "/trackers/api/ai/{productName}:{version}?url={url}"
   * Import artifacts list to {productName}-{version}, {url} here is the URL where a text file with artifacts list in it. For the format of the artifacts list, see: Artifacts_List_Format
   * Like: `PUT /trackers/api/ai/EAP:6.2.4?url=http://localhost/artis.txt`

* PUT "/trackers/api/aiu/{productName}:{version}"
   * Import artifacts list to {productName}-{version}, by uploading a artifacts list file. For the format of the artifacts list, see: Artifacts_List_Format
