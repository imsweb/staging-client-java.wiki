#### Description

Return a `Set` of schema identifiers which a table is used in.

A schema can use a table in the following places:

- schema selection
- an an inclusion/exclusion for a mapping
- the table path of a mapping

```java
Set<String> getInvolvedSchemas(String tableId)
```

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// list all schemas which use the table "ssf1_jpd"
Set<String> schemas = _STAGING.getInvolvedSchemas("ssf1_jpd");
Assert.assertEquals(Sets.newHashSet("kidney_renal_pelvis", "bladder", "urethra")), 
    schemas);
```