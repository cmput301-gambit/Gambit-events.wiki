# Notification Spike (US 01.03.01, 01.03.02)

## Goal
Let an entrant know if they won or lost a lottery.

## Approach
Each lottery decides who gets a notification. Once the registration period ends, the draw (US 02.05.01, built by someone else on the team) randomly picks the winners. Right after that, everyone on that lottery's waitlist gets one message saved in Firestore: winners get a "you won" message and everyone else gets a "you lost" message. Each message is saved with the person's ID (recipientId), so it goes to the right person.
When someone opens the app, it shows all the messages saved for their ID as a list, like an inbox. If the app is already open when a new message comes in, it can also show a phone notification at the top of the screen.

## Library
The inbox list doesn't need anything new. It uses Firestore and Jetpack Compose, which we already have.
For the phone notification, we would use NotificationCompat, which is Android's built-in tool for notifications. "Compat" means it works the same on old and new Android phones. We give it an icon, a title and the message text, and it shows the notification. This needs TA approval.
It needs two setup steps: a notification channel (a category like "Lottery results" that users can turn on or off), and asking the user for permission on Android 13 and newer.
We are not using Firebase Cloud Messaging for now (see risks).

## Risks
- If the app is closed, we can't send a phone notification. That needs a server running all the time, and we don't have one. Firebase has one (Cloud Functions), but I think it needs the paid plan. The person still sees their message next time they open the app.
- If the user says no to notifications, they won't get the phone notification, but the message is still in their inbox.
- The draw is what creates the messages, and someone else is building it. We need to agree on what goes in each message so our code works together.

## Decision for halfway
Build the inbox first, since it always works. Add phone notifications after halfway if we have time.