Everything starts with getting an instance of the `Staging` object.  Algorithms are external .ZIP files that are included in each release page. Download the file and initialize the `Staging` instance in one these ways:

### Load from `Path`

```java
Staging staging = Staging.getInstance(Paths.get("C:/path/to/algorithm/cs.02.05.50.zip"));
```

### Load from `String` representing a full path

```java
Staging staging = Staging.getInstance("C:/path/to/algorithm/cs.02.05.50.zip");
```

### Load from a `InputStream`
```java
try (InputStream is = Files.newInputStream(zipFilePath)) {
   Staging staging = Staging.getInstance(is);
}
```

The staging entity supports the following APIs:

| API | Description          |
| ------------- | ----------- |
| [[findMatchingTableRow]] | For a given table, return the index of the row that matches the key/value combination |
| [[getInputs]] | Looks at all tables involved in the mapping and returns a list of input keys that may be used during staging |
| [[getInvolvedSchemas]] | Return a list of schema identifiers which the specified table is used in |
| [[getInvolvedTables]] | Return a list of tables identifiers involved in the specified schema |
| [[getOutputs]] | Looks at all tables involved in the mapping and returns a list of output keys that may be created during staging |
| [[getSchema]] | Return a schema based on schema identifier |
| [[getSchemaIds]] | Return the complete list a schema identifiers |
| [[getTable]] | Return a table based on table identifier |
| [[getTableIds]] | Return the complete list of table identifiers |
| [[isCodeValid]] | Return `true` if the passed field and value are valid in the specified schema |
| [[isValidHistology]] | Return `true` if the histology is valid | 
| [[isValidSite]] | Return `true` if the primary site is valid |
| [[lookupSchema]] | Look up a schema based on a set of inputs |
| [[stage]] | Stage a case |