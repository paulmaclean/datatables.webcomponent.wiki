#### type `Function`

Updates the table data with the given col index sorted. If the order is left null, the sort will be toggled between asc and desc (starting at asc)

#### Syntax

```typescript
sortCol(index: number, order = null): void
```

#### Usage
```typescript
dataTable.sortCol(0)
```