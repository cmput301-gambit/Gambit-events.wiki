In order to schedule notifications across multiple devices, regardless of whether the devices of the entrants and campsite owners are off or on, we need a consistent way to process and send notifications to the app's users.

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
