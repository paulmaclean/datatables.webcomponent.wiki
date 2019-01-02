### `ajax`
#### Type: `AjaxOpts`
#### Default: 
```typescript
{ 
    url: ''
}
```

The ajax property sets the options for ajax retrieval of data.

#### example
```typescript
render() {
    return html`
        <example-data-table .ajax="${ {url: 'http://some-api/endpoint'} }"></example-data-table>
    `
}

```