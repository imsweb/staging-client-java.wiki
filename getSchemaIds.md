#### API

```java
public Set<String> getSchemaIds()
```

#### Description

Return a `Set` of all schema identifiers.

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.assertEquals(153, staging.getSchemaIds().size());
Assert.assertTrue(staging.getSchemaIds().contains("urethra"));
```