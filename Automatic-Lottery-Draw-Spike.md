In order to schedule notifications across multiple devices, regardless of whether the devices of the entrants and campsite owners are off or on, we need a consistent way to process and send notifications to the app's users.

[#66](../issues/66)

## Automatic Lottery Draw Options

Firebase
- Would run a single time each day, independent of each user device.
- Interacting with multiple data types should be fairly straight forward, so converting localDate to be stored in Firebase should not be a large problem.
- Firebase is able to schedule events and will be our best option for consistency across devices for scheduling notifications.

WorkManager on device
- Would be instantiated for each device
- Primarily used when trying to delay a device specific function passed lifecycle.
- Under certain conditions WorkManager will not run, meaning that lotteries could fail to update the entrants. (Such as the device being restarted or powered off a certain way or being ran on specific android devices.

draw-on-next-open fallback:
- Would draw the lotteries when the campsite owner opens their app next.
- Would provide inconsistent times or missed lotteries depending on when/if the campsite owner opens their app.
- This would be a fallback and should not be considered as our primary method for scheduling notifications.

## Recommended Approach
By using Firebase we are able to ignore the current states of the campsite owners and entrants, which will allow consistent and safe lottery draws with minimal risk of unexpected behaviour.

Firebase includes a onSchedule handler, which we are able to set, to allow our server to run functions at specific times. An example used in the Firebase documentation explored clearing inactive user accounts once daily. Which would be straightforward to modify such that instead of clearing inactive user accounts it checks what lotteries have ended that day, split the entrants into winners and losers, and send relevant notifications.

## Caveat
The primary difficulty would be that onSchedule would not be able to interact with our android apps directly. 
The solution we are able to implement is move the logic that draws lottery winners randomly from the lottery class into our Firebase. So instead of lottery winners being drawn from a function within the app, the Firebase takes the lists of entrants (which will already be stored in Firebase) and will randomly take the correct amount of random entrants and put them into the winner and loser categories. Then everytime our android app starts up, after a notification refresh, or after a certain amount of time, we'd be able to have the app fetch that user's notifications and process additional data outside of Firebase.

This should be fairly simple to implement once the Firebase is up with classes and objects being stored correctly.