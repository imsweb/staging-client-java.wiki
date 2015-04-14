#### API

```java
public StagingSchema getSchema(String id)
```

#### Description

Get a `StagingSchema` based on schema identifier.

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.assertNull(staging.getSchema("bad_schema_name"));
Assert.assertNotNull(staging.getSchema("brain"));
Assert.assertEquals(Integer.valueOf(143), staging.getSchema("brain").getSchemaNum());
```