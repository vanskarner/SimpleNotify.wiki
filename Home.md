Welcome to the SimpleNotify wiki!

The basic thing to understand is that notifications should be constructed as follows:

```mermaid
flowchart TB
A --o D[asBasic, asBigText, asInbox, asDuoMessaging, ...]
B --o E[extras, progress, useChannel, addAction,...]
C --o F[generateBuilder, show]
A[I. Choose a notification type] --> B[II. Specify some details]
B --> C[III. Produce final notification]

classDef smallText font-size:13px
style A fill:#9C27B0,color:#fff
style B fill:#2196F3,color:#fff
style C fill:#FF5722,color:#fff
class D smallText
class E smallText
class F smallText
```

While you can arrange the order as you prefer, this approach is suggested because it provides more context to the resulting notification. Here is an example:

```Kotlin
SimpleNotify.with(context)
    // I. Choose a notification type
    .asBasic { ... } 
    // II. Specify some details
    .proggress{ ... }
    .extra{...}
    // III. Produce final notification
    .show()
```

Now you can move on to the following sections: [Notification Types](https://github.com/vanskarner/SimpleNotify/wiki/Notification-Types) and [Additional Features](https://github.com/vanskarner/SimpleNotify/wiki/Additional-Features)
