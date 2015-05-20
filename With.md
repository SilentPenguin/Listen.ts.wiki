### With Receiver

```Typescript
Listen.to.sender<T extends Function>(sender: T).with.receiver(receiver: T) : IConnection<T>;
```

Creates an [`IConnection<T>`](./IConnection) between `sender` and `receiver`. This connection will be activated whenever `sender` is called. If the connection already exists, it will be returned instead.

The arguments, and return type, of `sender` must match those of `receiver`.

```Typescript
class MyClass {
    @sender
    sender(value: any){ }
    @receiver
    receiver(value: any){ }
    constructor() {
        Listen.to.sender(this.sender).with.receiver(this.receiver);
    }
}
```

### With Function

```Typescript
Listen.to.sender<T extends Function>(sender: T).with.function(func: T) : IConnection<T>;
```

Uses a function as a receiver instead of a method.
The arguments, and return type, of `sender` must match those of `func`.

```Typescript
class MyClass {
    @sender
    sender(value: any){ }
}

function MyReceiver(value: any) { }

var instance = new MyClass();
Listen.to.sender(instance.sender).with.function(MyReceiver);
```