### Listen To Sender
```Typescript
Listen.to.sender<T extends Function>(sender: T): ISenderQuery<T>
```
Creates an [`ISenderQuery`](./ISenderQuery). A sender query allows you to then create or destroy a connection.