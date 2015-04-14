#### API

```java
public boolean isValidHistology(String histology)
```

#### Description

Return true if the passed code is a valid histology.

#### Examples

```java
Staging staging = Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// invalid histologies
Assert.assertFalse(staging.isValidHistology(null));
Assert.assertFalse(staging.isValidHistology(""));
Assert.assertFalse(staging.isValidHistology("810"));
Assert.assertFalse(staging.isValidHistology("8176"));

// valid histologies
Assert.assertTrue(staging.isValidHistology("8000"));
Assert.assertTrue(staging.isValidHistology("8201"));
```