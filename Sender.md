### Sender

```typescript
@sender
```

The sender decorator marks a member as a sender.

When calling a sender, any connections will be triggered. The original implementation will not be called.

```typescript
class MyClass {
    @sender
    sender() {
        console.log("never logs");
    }
    
    @receiver
    firstReceiver() {
        console.log("logs second");
    }

    @receiver
    secondReceiver() {
        console.log("logs first");
    }
    
    constructor() {
        Listen.to.sender(this.sender).with.receiver(this.secondReceiver);
        Listen.to.sender(this.sender).with.receiver(this.firstReceiver);
        this.sender(); //will trigger this.secondReceiver and this.firstReceiver
    }
}