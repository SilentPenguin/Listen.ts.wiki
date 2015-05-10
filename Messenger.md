### Messenger

```typescript
@messenger
```

The messenger decorator marks a member as a messenger.

When calling a messenger, the messenger body will be called. Any connected messengers and [receivers](./Receiver) will also be called.

```typescript
class MyClass {
    @sender
    sender() { }
    
    @messenger
    messenger() {
        console.log("logs first");
    }

    @receiver
    secondReceiver() {
        console.log("logs second");
    }
    
    constructor() {
        Listen.to.sender(this.sender).with.receiver(this.messenger);
        Listen.to.sender(this.messenger).with.receiver(this.receiver);
        this.sender(); //will trigger this.messenger and then this.receiver
    }
}