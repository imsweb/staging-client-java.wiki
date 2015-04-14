A `StagingTable` represents the building blocks of the staging instructions specified in a `StagingSchema`. Tables are used to define schema selection criteria, input validation and staging logic. A `StagingTable` includes the following information:

- table identifier (i.e. "ajcc7_stage")
- algorithm identifier (i.e. "cs")
- algorithm version (i.e. "02.05.50")
- name
- title, subtitle, description, notes and footnotes
- list of column definitions
- list of table data

To get a `Set` of all table identifiers,

```java
Set<String> tableIds = staging.getTableIds();
```

That `Set` will be quite large. To get a `Set` of table indentifiers involved in a particular schema,

```java
Set<String> tableIds = staging.getInvolvedTables("prostate");
```

To get a single table by identifer,

```java
StagingTable table = staging.getTable("ajcc7_stage");
```