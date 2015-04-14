#### API

```java
public boolean isValidSite(String site)
```

#### Description

Return true if the passed code is a valid primary site.

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// invalid sites
Assert.assertFalse(staging.isValidSite(null));
Assert.assertFalse(staging.isValidSite(""));
Assert.assertFalse(staging.isValidSite("C21"));
Assert.assertFalse(staging.isValidSite("C115"));

// valid site
Assert.assertTrue(staging.isValidSite("C509"));
```