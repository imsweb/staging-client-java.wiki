#### API

```java
public StagingTable getTable(String id)
```

#### Description

Get a `StagingTable` based on table identifier.

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.assertNotNull(staging.getTable("extension_bdi"));
Assert.assertEquals("Extension", staging.getTable("extension_bdi").getName());
```