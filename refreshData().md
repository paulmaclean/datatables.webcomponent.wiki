#### type `Function`

Updates the table data with the given data set. Dataset must be a uniform array of objects (ie `[{'x' : 1, 'y' :1}, {'x' : 2, 'y' :2}]`  will work, `[{'x' : 1, 'y' :1}, {'x' : 2, 'b' :2}]` will fail).  

#### Syntax

```typescript
refreshData(data: Array<any>, applyFilters = false, currentPage = 1): void
```

#### Usage
```typescript
dataTable.refreshData([{'x' : 1, 'y' :1}, {'x' : 2, 'y' :2}])
```