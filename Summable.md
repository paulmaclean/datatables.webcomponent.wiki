### `data`
#### Type: `SummableOpts`
#### Default: 
```typescript
{ 
    enabled: true,
    colIndexes: [],
    formatter: (val, index) => {
       return new Intl.NumberFormat('en-UD').format(val)
    }
}
```

The summable property sets the options for summing columns. The `colIndexes` array indicated which columns are to be summed. 

#### example
```typescript
render() {
    return html`
        <example-data-table .summable="${ {colIndexes: [5]} }"></example-data-table>
    `
}

```

#### example with different formatters
```typescript
 render() {
        return html`
            <example-data-table 
                .data="${sampleData.default}"
                .summable="${ {
                                colIndexes: [1, 2], 
                                formatter: (val, index) => {
                                     if(index == 1) {
                                         return currencyFormatter.format(val)}} 
                                     } 
                                     return new Intl.NumberFormat('en-UD').format(val)
                               }
                            }"
                .filterable="${ {colIndexes: [5]} }"
                .paginatable="${ {resultsPerPage: 5} }"
                >
            </example-data-table>`
    }
...
const currencyFormatter = new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
    minimumFractionDigits: 2
});
```