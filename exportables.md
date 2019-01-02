### `exportables`
#### Type: `Array<ExportableOpts>`
#### Default: 
```typescript
[
    {'type': 'csv', 'enabled': true, filename: 'export.csv'}
]
```

The exportables property sets the options for exporting a table. Currently, only csv is supported.

#### example
```typescript
render() {
    //disable the csv export button
    return html`
        <example-data-table .exportables="${ [type:'csv', 'enabled': false] }"></example-data-table>
    `
}

```