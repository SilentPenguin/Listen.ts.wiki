### Withhold Receiver

```Typescript
Listen.to.sender<T>(sender: T).withhold.receiver<T>(receiver: T)
    : IConnection<T>;
```

Removes a previously created [```IConnection<T>```](./IConnection) between `sender` and `receiver`.

```Typescript
class MyClass {
    @sender
    sender(value: any){ }
    @receiver
    receiver(value: any){ }
    constructor() {
        Listen.to.sender(this.sender).with.receiver(this.receiver);
        Listen.to.sender(this.sender).withhold.receiver(this.receiver);
        this.sender(); //receiver is not called
    }
}
```


### Withhold Function

```Typescript
Listen.to.sender<T extends Function>(sender: T).withhold.function(func: T) : IConnection<T>;
```

Removes a function connection.

```Typescript
class MyClass {
    @sender
    sender(value: any){ }
}

function MyReceiver(value: any) { }

var instance = new MyClass();
Listen.to.sender(instance.sender).with.function(MyReceiver);
```
