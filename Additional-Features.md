### Common Attributes
All notification types have as base attributes:

| Name | Description |
| --- | --- |
| id | ID of the notification |
| tag | String identifier for a notification. |
| smallIcon | Notification icon |
| largeIcon | Large icon that is shown in the notification |
| contentIntent | Supply a PendingIntent to send when the notification is clicked. |
| autoCancel | Makes the notification cancel when you press on it. |
| timeoutAfter | Specifies the time at which this notification should be canceled. |
| subText | Information displayed in the header area of the notification. |

### Actions
Through actions, it is possible to add buttons to the notification, allowing tasks or commands to be executed quickly. There are 2 types of actions:

- Action : Adds a basic action to the notification.
- ReplyAction: Action that allows you to enter text directly into the notification.

Only up to 3 action buttons are allowed (According to [Android](https://developer.android.com/develop/ui/views/notifications/build-notification?hl=es-419#Actions)). However, some types of notifications, such as [incoming call notifications](https://github.com/vanskarner/SimpleNotify/wiki/Notification-Types#call), already have two pre-assigned actions, limiting the ability to add just one additional action.

| Actions | When you press replyAction(Respond) |
| --- | --- |
| ![basic_actions](https://github.com/user-attachments/assets/b3cfc94a-ec00-4ec9-aa0e-3576d9e03a3f) | ![basic_actions_1](https://github.com/user-attachments/assets/85054ef7-929c-475a-a8c5-14d8d2115cc0) |

```Kotlin
SimpleNotify.with(context)
    .asBasic {
        title = "Dina Corruptuarte: Waykis case in the shadows"
        text = "An alleged criminal network dedicated to influence peddling"
    }
    .addReplyAction {
        title = "Respond"
        replyPending = myReplyActionPending
        remote = RemoteInput.Builder("some_key").setLabel("Response").build()
    }
    .addAction {
        title = "Impeachment"
        pending = myImpeachmentPending
    }
    .addAction {
        title = "Report"
        pending = myReportPending
    }
    .show()
```

### Progress
Use the progress function when you need to specify the details of a pending process. When this function is used without specifying a channel (with `useChannel()`), a default channel will be assigned for progress (starting from API 26).

Although progress can be specified for any type of notification, it will not be displayed for the following types: [Call](https://github.com/vanskarner/SimpleNotify/wiki/Notification-Types#call), [DuoMessaging](https://github.com/vanskarner/SimpleNotify/wiki/Notification-Types#duomessaging) and [GroupMessaging](https://github.com/vanskarner/SimpleNotify/wiki/Notification-Types#groupmessaging).

|progress | indeterminate progress |
| --- | --- |
| ![basic_progress](https://github.com/user-attachments/assets/77d403d2-f7e0-4890-82a5-a8ccd2232b02) | ![basic_progress_indeterminate](https://github.com/user-attachments/assets/c7687f7f-5861-49e5-8095-b0cfa2f3b58d) |

```Kotlin
//progress 
SimpleNotify.with(context)
    .asBasic {
        smallIcon = R.drawable.baseline_file_download_24
        title = if (progress < 100) "Downloading Dina's File" else "Dina Files Available"
        subText = if (progress < 100) "${progress}%" else "Complete download"
        text = if (progress < 100) "${100 - progress} seconds left" else "Investigations downloaded successfully. Be careful."
    }
    .progress {
        currentValue = progress
        hide = progress == 100
    }
    .show()
```
```Kotlin
//indeterminate progress
SimpleNotify.with(context)
    .asBasic {
        smallIcon = R.drawable.baseline_file_download_24
        title = if (progress < 100) "Downloading Dina's File" else "Dina Files Available"
        subText = if (progress < 100) "Downloading..." else "Complete download"
        text = if (progress < 100) "Please wait..." else "Investigations downloaded successfully. Be careful."
    }
    .progress {
        indeterminate = true
        hide = progress == 100
    }
    .show()
```

### Channels
Starting from API 26, channels must be specified. If no channels are specified, SimpleNotify will assign default channels based on the type of notification to be displayed or generated. These are the channels managed by **SimpleNotify** if no channel is specified:

- Default channel: Used for all notification types except for **Call**, **DuoMessaging**, **GroupMessaging**, and those using the progress function.
- Default channel for progress: Used for notifications that use the progress function.
- Default channel for calls: Used by all types of call notifications.
- Default channel for messaging: Used by **DuoMessaging** and **GroupMessaging** types.

You can specify your channel using the `useChannel()` method, as long as you have created the channel beforehand; otherwise, the default channels will be used.

```Kotlin
SimpleNotify.with(context)
    .asBasic {
        title = "Peru: Corrupt pact and millionaire arms purchases"
        text = "Emergencies in health, housing and education are left aside"
    }
    .useChannel("MyCustomChannelId")
    .show()
```

### Grouping notifications
You can group different styles of notifications into a single group, meeting the following conditions:

1. First specify the **groupKey** in `extras()`.
2. Specify the notification that activates the group with the `stackable()` method.

![stacking_2](https://github.com/user-attachments/assets/89017938-363f-45ff-a53d-80b26762d9a9)

```Kotlin
//Notifications that specify the same group key
SimpleNotify.with(context)
    .asBasic {
        title = "Dina Balearte: Order with bullets and promotions"
        text = "Promotions after repression, a touch of presidential irony."
    }
    .extras {
        groupKey = "Samples"
    }
    .show()

//other notifications with the same groupKey...

//Any notification that activates the notification grouping feature:
SimpleNotify.with(context)
    .asInbox {
        title = "3 New mails from Dina"
        text = "3 new messages from the unpresentable"
        lines = arrayListOf(
            "Cover-up of fugitive Cerrón.",
            "Cover-up of fugitive Nicanor.",
            "Work to favor The Pact."
        )
    }
    .extras {
        groupKey = "Samples"
    }
    .stackable {
        smallIcon = R.drawable.baseline_handshake_24
        title = "The Corrupt Pact"
        summaryText = "Important"
    }
    .show()
```

Starting from API 24, [Android automatically groups notifications](https://developer.android.com/develop/ui/views/notifications/group?hl=es-419#automatic-grouping) if no group key is specified.

### Extras
You can add more details to your final notification and even modify the default values of each notification type using the `extras()` method.

```Kotlin
SimpleNotify.with(context)
    .asBasic {
        title = "Wake up"
        text = "Time to get up and face reality"
    }
    .extras {
        priority = NotificationCompat.PRIORITY_HIGH
        sounds = myCustomSound
        category = NotificationCompat.CATEGORY_ALARM
        //and others...
    }
    .show()
```
