# Notification Spike (US 01.03.01, 01.03.02)

## Goal
Let an entrant know if they won or lost a lottery.

## Approach
Each lottery decides who gets a notification. Once the registration period ends, the draw (US 02.05.01, built by someone else on the team) randomly picks the winners. Right after that, everyone on that lottery's waitlist gets one message saved in Firestore: winners get a "you won" message and everyone else gets a "you lost" message. Each message is saved with the person's ID (recipientId), so it goes to the right person.
When someone opens the app, it shows all the messages saved for their ID as a list, like an inbox. If the app is already open when a new message comes in, it can also show a phone notification at the top of the screen.

## Library
For the inbox, we don't need any new library. When the draw finishes, it saves a won or lost message in Firestore for everyone on that lottery's waitlist, tagged with their ID (recipientId). The app reads that person's messages from Firestore and shows them as a list using Jetpack Compose, with the newest at the top. It's a list because someone might enter more than one lottery and get more than one message. We already use Firestore and Jetpack Compose in the project.
The only new library is NotificationCompat, which is Android's built-in tool for showing a notification at the top of the phone. We give it an icon, a title and the message text, and it shows the notification. This needs TA approval.
It needs two setup steps: a notification channel (a category like "Lottery results" that users can turn on or off), and asking the user for permission on Android 13 and newer.
We are not using Firebase Cloud Messaging for now (see risks).

## Risks
- If the app is fully closed, we can't show a phone notification. Sending one to a closed app needs Firebase Cloud Messaging and a separate server that is always running to send it, and we don't have one. Firebase has one (Cloud Functions), but I think it needs the paid plan. The notification still works if the app is open or running in the background, and the person always sees their message in the inbox next time they open the app.
- If the user says no to notifications, they won't get the phone notification, but the message is still in their inbox.
- The draw is what creates the messages, and someone else is building it. We need to agree on what goes in each message so our code works together.

## Decision for halfway
For halfway, the inbox is how entrants receive their win or lose notification, so it covers US 01.03.01 and 01.03.02. We build it first because it always works, even if the app was closed or notifications are turned off. Phone notifications (NotificationCompat) are an extra. We add them before halfway if we have time, otherwise after.