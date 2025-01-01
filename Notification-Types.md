## Notification Types
SimpleNotify is based on the use of notification types, only after choosing a notification type can the desired notification be displayed or generated.

### Basic
The simplest notification

![basic_type](https://github.com/user-attachments/assets/c7219a0f-eeea-4706-bec4-52e5ac3c7e94)

```Kotlin
SimpleNotify.with(context)
    .asBasic {
        title = "Peru: Corrupt pact and millionaire arms purchases"
        text = "Emergencies in health, housing and education are left aside"
    }
    .show()
```

### BigText
Use it to present extended messages.

| Expanded | Collapsed |
|---|---|
| ![bigtext_type](https://github.com/user-attachments/assets/6195c1c0-1dc6-484d-9d63-f18ab30eb50e) | ![bigtext_collapsed](https://github.com/user-attachments/assets/39621454-ef0f-45c1-bff0-7172f0d883e0) |

```Kotlin
SimpleNotify.with(context)
    .asBigText {
        title = "Dina Basurearte: With her phrase “Your mom!"
        text = "Dina responds to citizen with: your mom!"
        bigText = "Peru's President Dina Boluarte replied \"your mom\" to a citizen who called her \"corrupt\" during the 203rd independence anniversary parade. She remained smiling, raised her hand, and continued thanking the audience despite the incident."
    }
    .show()
```

### Inbox
Notification with multiple lines, you can use it for email messages.

| Expanded | Collapsed |
|---|---|
| ![inbox_type](https://github.com/user-attachments/assets/512a972c-0c4f-400c-ac2d-f5f083bf49ba) | ![inbox_collapsed](https://github.com/user-attachments/assets/9eebe8ca-4e6a-419e-b0ae-bb27b5e0f6c7) |


```Kotlin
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
    .show()
```

### BigPicture
Use it when you need to display a large and relevant image in your notification to attract users' attention.

| Expanded | Collapsed |
|---|---|
| ![bigpicture_type](https://github.com/user-attachments/assets/0f320723-7cac-4fb8-a87c-c787334b0a82) | ![bigpicture_collapsed](https://github.com/user-attachments/assets/31791cc9-006b-4aed-b247-4d56d7f483ae) |

```Kotlin
SimpleNotify.with(context)
    .asBigPicture {
        title = "Dina Balearte's Rolex watches"
        text = "Luxury watches in loan quality."
        summaryText = "Passive bribery punishes officials who accept bribes with imprisonment and disqualification."
        image = BitmapFactory.decodeStream(myInputStream)
    }
    .show()
```

### DuoMessaging
Use it for messages in a conversation between 2 people (you and your contact).

![duomessaging_](https://github.com/user-attachments/assets/2ad14a0d-fd88-46b7-885f-217fe3d14b2c)

The example image includes actions such as “Respond” and “Mute”, which are not specified in the example code.

```Kotlin
SimpleNotify.with(context)
    .asDuoMessaging {
       //You could also not specify “you”, but it will have a generic image as a photo.
        you = Person.Builder()
                .setName("You")
                .setIcon(myIcon)
                .build()
        contact = Person.Builder()
                .setName("Dina")
                .setIcon(contactIcon)
                .build()
        messages = arrayListOf(
                NotifyMessaging.YourMsg(
                    " President, what do you think about the fact that most people call you 'Dina the Killer'?",
                    System.currentTimeMillis() - (3 * 60 * 1000)
                ),
                NotifyMessaging.ContactMsg(
                    "I ask those who shout these words, who have killed our brothers in these violent demonstrations?",
                    System.currentTimeMillis() - (1 * 60 * 1000)
                ),
                NotifyMessaging.ContactMsg(
                    "It was they themselves",
                    System.currentTimeMillis()
                )
            )
    }
    .show()
```

### GroupMessaging
Use it for messages in a conversation between several people (more than 2 people).

![groupmessaging_](https://github.com/user-attachments/assets/a585388c-0ead-4ce4-8df4-883c7e8ea9db)

The example image includes actions such as “Respond” and “Mute”, which are not specified in the example code.

```Kotlin
SimpleNotify.with(context)
    .asGroupMessaging {
        conversationTitle = "Government slips"
       //You could also not specify “you”, but it will have a generic image as a photo.
        you = Person.Builder()
                .setName("You")
                .setIcon(activity.iconFromAssets("sample_avatar.jpg"))
                .build()
        messages = arrayListOf(
                NotifyMessaging.YourMsg(
                    "Dina, your Minister of Education said that the protesters in your government are rats and have no human rights.",
                    System.currentTimeMillis() - (3 * 60 * 1000)
                ),
                NotifyMessaging.ContactMsg(
                    "Damm, Morgan, now that you've said it, can you say it again?",
                    System.currentTimeMillis() - (2 * 60 * 1000),
                    Person.Builder()
                        .setName("Dina")
                        .setIcon(dinaIcon)
                        .build()
                ),
                NotifyMessaging.ContactMsg(
                    "Human rights are for people, not for rats.",
                    System.currentTimeMillis(),
                    Person.Builder()
                        .setName("Morgan")
                        .setIcon(morganIcon)
                        .build()
                )
            )
    }
    .show()
```

### Call
Use it for call-related notifications. Currently there are 3 types: “incoming”, “ongoing” and “screening”.

In the case of call notifications, it is recommended to use them in a service and pass the generated notification to the `startForeground()` method, since Android has restrictions in some APIs on this type of notifications.

| incoming| ongoing| screening |
|---|---|---|
|![call_incoming](https://github.com/user-attachments/assets/8eda6fbe-e978-4cc1-aeb4-604e90b2bdf1)|![call_ongoing](https://github.com/user-attachments/assets/68d94bcc-5682-455b-b844-ff245894b994)|![call_screening](https://github.com/user-attachments/assets/b03b0764-1a00-42df-91f5-713ef5c36c02)|

```Kotlin
//For incoming
SimpleNotify.with(this)
    .asCall {
        type = "incoming"
        caller = Person.Builder()
            .setName("Dina Balearte")
            .setIcon(IconCompat.createWithBitmap(dinaBitmap))
            .build()
        answer = myAnswerIntent
        declineOrHangup = myDeclineIntent
    }
    .addAction {
        icon = R.drawable.baseline_video_camera_front_24
        title = "Screen Call"
        pending = screenCallPending
    }
    .generateBuilder()
```
```Kotlin
//For ongoing
SimpleNotify.with(this)
    .asCall {
        type = "ongoing"
        caller = Person.Builder()
            .setName("Ministroll")
            .setIcon(IconCompat.createWithBitmap(ministrollBitmap))
            .build()
        declineOrHangup = hangUpIntent
    }
    .generateBuilder()
```
```Kotlin
//For screening
SimpleNotify.with(this)
    .asCall {
        type = "screening"
        caller = Person.Builder()
            .setName("Morgan")
            .setIcon(IconCompat.createWithBitmap(morganBitmap))
            .build()
        answer = myAnswerIntent
        declineOrHangup = hangUpIntent
    }
    .generateBuilder()
```

### CustomDesign
Use it to customize the design of your notifications.

| Expanded | collapsed |
|---|---|
|![custom_expanded](https://github.com/user-attachments/assets/4c332cf9-7952-4d8e-be04-e09bf21cad69)|![custom_collapsed](https://github.com/user-attachments/assets/a0badd42-5b21-493a-8950-03f6c862f901)|

```Kotlin
SimpleNotify.with(activity)
    .asCustomDesign {
        smallRemoteViews = {
            RemoteViews(activity.packageName, R.layout.small_notification_1)
        }
        largeRemoteViews = {
            RemoteViews(activity.packageName, R.layout.large_notification_1)
        }
    }
    .show()
```

You can create specific designs depending on your interests(This example is in the app module):

![custom_ counter_expanded](https://github.com/user-attachments/assets/37dbfcf5-e889-4a5a-a4dd-943490f636fa)

Skip to the additional features section to complete this quick guide.