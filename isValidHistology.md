#### Description

Return true if the passed code is a valid histology O3 value.

```java
public boolean isValidHistology(String histology)
```

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// non-valid values
Assert.assertFalse(staging.isValidHistology(null));
Assert.assertFalse(staging.isValidHistology(""));
Assert.assertFalse(staging.isValidHistology("810"));
Assert.assertFalse(staging.isValidHistology("8176"));

// valid values
Assert.assertTrue(staging.isValidHistology("8000"));
Assert.assertTrue(staging.isValidHistology("8201"));
```