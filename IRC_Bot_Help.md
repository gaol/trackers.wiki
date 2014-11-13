IRC Bot Help
====

   1. `version of <Artifact ID> in <PROD Name>:<VERSION>`
      * Query artifact's version in specified product version.

> version of ironjacamar-common-api in EAP:6.3.2

   2. `cves of <PROD Name>:<VERSION>`
      * Query CVEs of specified product version

> cves of EAP:6.2.4

   3. `artifacts of CVE-XXXX-XXXX`
      * Query affected artifacts list of specified CVE number

> artifacts of CVE-2014-3577

   4. `components of CVE-XXXX-XXXX`
      * Query affected native components of specified CVE number. Here native means non-Java components.

> components of CVE-2014-3583

   5. `products of CVE-XXXX-XXXX`
      * Query affected product versions of specified CVE number.

> products of CVE-2012-3657

   6. `groupid of <Artifact Id>`
      * Query the groupIds of specified artifact id

> groupid of ironjacamar-common-api

   7. `artifacts of <Group Id>`
      * Query artifact ids of specified group id

> artifacts of org.jboss.ironjacamar
