### `filterable`
#### Type: `FilterableOpts`
#### Default: 
```typescript
{ 
    enabled: true,
    colIndexes: [],
}
```

The filterable property sets the options for filterting columns. The `colIndexes` array indicated which columns are to be filterable. 

#### example
```typescript
render() {
    return html`
        <example-data-table .filterable="${ {colIndexes: [1]} }"></example-data-table>
    `
}

```