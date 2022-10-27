[Collaborative Stage](https://cancerstaging.org/cstage/) is a unified data collection system designed to provide a common data set to meet the needs of all three staging systems (TNM, SEER EOD, and SEER SS). It provides a comprehensive system to improve data quality by standardizing rules for timing, clinical and pathologic assessments, and compatibility across all of the systems for all cancer sites.

To include Collaborative Stage in your project, use the following dependency:

```groovy
implementation 'com.imsweb:staging-client-java-cs:x.x.x'
```

To use the Collaborative Stage algorithm use the `CsDataProvider`.

```java
Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));
```