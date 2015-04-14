#### Description

Return a `Set` of all table identifiers.

```java
public Set<String> getTableIds()
```

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.assertTrue(staging.getTableIds().size() > 0);
Assert.assertTrue(staging.getTableIds().contains("extension_bdi"));
```