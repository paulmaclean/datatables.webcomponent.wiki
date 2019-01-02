#### type `Function`

Provides a download link to the user with the dataset, given an exportable.

#### Syntax

```typescript
export(exportable: ExportableOpts): void
```

#### Usage
```typescript
dataTable.export({'type': 'csv', 'enabled': true, 'filename': 'afilename.csv' })