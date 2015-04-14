#### Description

Return a `Set` of all schema identifiers.

```java
public Set<String> getSchemaIds()
```

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.assertEquals(153, staging.getSchemaIds().size());
Assert.assertTrue(staging.getSchemaIds().contains("urethra"));
```