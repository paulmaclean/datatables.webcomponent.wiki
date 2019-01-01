### `data`
#### Type: `Array<any>`
#### Default: `[]`

The data property must be an array of objects all containing the same keys.

#### example
```typescript
render() {
    return html`
        <example-data-table .data="${[{'x':1, 'y': 1}, {'x':2, 'y': 2}]}"></example-data-table>
    `
}

```


