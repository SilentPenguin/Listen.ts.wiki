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

