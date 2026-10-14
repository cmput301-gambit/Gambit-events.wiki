# CRC Cards
Owner: Muhanad Sawalha

Each card lists a class, its responsibilities, and its collaborators. Screens, ViewModels, and FireStore helpers will be added in part 3. Repositories for part 3 are already included but may be ignored for part 2. 

**Cards are still awaiting review. User story codes will be added to responsibilities and a relationship diagram will be added as well.**

**Legend:** Bold names are classes. `<<interface>>` marks an interface card. "Implements" names the interface a class implements.

## Users and Roles
A User is identified by their device and can hold one or more roles (Entrant, CampsiteOwner, Admin).

<img width="800" alt="User" src="https://github.com/user-attachments/assets/61443f43-73fd-4655-b6c2-325c71a3b93d" />

<img width="800" alt="UserRepository" src="https://github.com/user-attachments/assets/6b449a29-ad9c-4e61-a08a-1fe05154dc18" />

<img width="800" alt="Entrant" src="https://github.com/user-attachments/assets/6a8d34d2-f89e-44a9-8ba5-e57145f18eb6" />

<img width="800" alt="CampsiteOwner" src="https://github.com/user-attachments/assets/5eaaf2b8-eb6f-46b5-bfc2-7a846c3149b5" />

<img width="800" alt="Admin" src="https://github.com/user-attachments/assets/a1ae83ad-35e8-4f82-9ed1-3c8a764835bd" />

## Campsites
Campsite listings, searching and filtering, ratings, and QR codes.

<img width="800" alt="Campsite" src="https://github.com/user-attachments/assets/87af7905-0305-46d1-b3c3-d695c1aef162" />

<img width="800" alt="CampsiteRepository" src="https://github.com/user-attachments/assets/3735fabc-eadb-42b7-995b-1fd81449bfb9" />

<img width="800" alt="CampsiteRating" src="https://github.com/user-attachments/assets/09ef0802-609d-4403-9684-c1b588137ce8" />

<img width="800" alt="CampsiteFilter" src="https://github.com/user-attachments/assets/f3876344-ecb5-469c-b047-196b120ce1d7" />

<img width="800" alt="QRCodeHandler" src="https://github.com/user-attachments/assets/1c4c8d8f-b03d-4754-a664-3c25e3925946" />

## Lotteries
Lottery setup, the waiting list, and drawing winners.

<img width="800" alt="Lottery" src="https://github.com/user-attachments/assets/4fe09889-f249-4adc-8745-78c8300b60b8" />

<img width="800" alt="LotteryRepository" src="https://github.com/user-attachments/assets/7405904d-6320-47cc-b1e9-b081d0215fdb" />

<img width="800" alt="WaitingList" src="https://github.com/user-attachments/assets/a8ef9f00-d859-4e90-9b2a-004dbc7cf2e7" />

## Reservations
Booking, cancelling, and rejecting reservations.

<img width="800" alt="Reservation" src="https://github.com/user-attachments/assets/f6c837cb-06d9-4994-83a9-1e2903e9cbe4" />

<img width="800" alt="ReservationRepository" src="https://github.com/user-attachments/assets/cbfd58d1-e900-410a-825b-d9f800d41eab" />

## Notifications
Delivering notifications and keeping an append-only log of them.

<img width="800" alt="Notification" src="https://github.com/user-attachments/assets/3692cdaa-01fe-4824-9bb6-2f846fe26ec9" />

<img width="800" alt="NotificationHandler" src="https://github.com/user-attachments/assets/3774f606-66b4-49a1-b4a0-e2beebd9568f" />

<img width="800" alt="NotificationLog" src="https://github.com/user-attachments/assets/ad5644b5-0a01-49c1-9dc5-a35f8b1c3835" />

## Images
Promo images and profile pictures.

<img width="800" alt="Image" src="https://github.com/user-attachments/assets/6eec574d-d03b-415e-8aad-01af3b8d69b8" />

<img width="800" alt="ImageRepository" src="https://github.com/user-attachments/assets/71dc80ab-f3e8-4c86-bdc6-2c445ef2ba95" />

## Shared
Interfaces and helper classes used across the app.

<img width="800" alt="Repository (interface)" src="https://github.com/user-attachments/assets/47edc9b9-9477-4495-8c29-2e65d62132cb" />

<img width="800" alt="DateRange" src="https://github.com/user-attachments/assets/9d3e4ac1-5816-4b49-b32d-98f693f6ec16" />