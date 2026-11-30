# Sprint Planning and Reviews

Owners: all team members.

Each table is the plan made at the start of the sprint: what was planned, who it was planned for, who finished it, and the pull requests that did the work. **Finished in** is the sprint in which the work was merged, so a story that slipped shows the later sprint.

Moved here from the team's planning spreadsheet on Nov 30, 2026, and checked against the GitHub issues and pull requests.

| Sprint | Dates | Items planned | Points | Finished as planned | Finished early | Finished in a later sprint |
|---|---|---|---|---|---|---|
| [Sprint 1](#sprint-1) | Oct 22 to Oct 28 | 13 | 28 | 11 | 0 | 2 |
| [Sprint 2](#sprint-2) | Oct 29 to Nov 6 | 25 | 49 | 18 | 3 | 4 |
| [Sprint 3](#sprint-3) | Nov 19 to Nov 25 | 21 | 40 | 9 | 1 | 11 |
| [Sprint 4](#sprint-4) | Nov 26 to Nov 30 | 19 | 46 | 14 | 5 | 0 |

## Sprint 1

**Dates:** Oct 22 to Oct 28, 2026  
**Goal:** Live demo: an owner creates a campsite, an entrant sees it in the list, and the data is visible in the Firestore console.

| Story | Title | Planned for | Done by | Points | Issue | Pull requests | Finished in |
|---|---|---|---|---|---|---|---|
| Task | Task: Android project skeleton and package structure | Muhanad | Muhanad | 1 | [#61](https://github.com/cmput301-gambit/Gambit-events/issues/61) | [commit 86d3967](https://github.com/cmput301-gambit/Gambit-events/commit/86d3967) | Sprint 1 |
| Task | Task: Firebase project and Firestore read/write | Muhanad | Muhanad | 5 | [#62](https://github.com/cmput301-gambit/Gambit-events/issues/62) | [#87](https://github.com/cmput301-gambit/Gambit-events/pull/87) | Sprint 1 |
| Task | Task: Repository interface, fake repositories and AppContainer | Muhanad | Muhanad | 1 | [#63](https://github.com/cmput301-gambit/Gambit-events/issues/63) | [#68](https://github.com/cmput301-gambit/Gambit-events/pull/68) | Sprint 1 |
| 01.09.01 | Be identified by my device, no username or password (User model, UserRepository) | Muhanad | Muhanad | 2 | [#51](https://github.com/cmput301-gambit/Gambit-events/issues/51) | [#70](https://github.com/cmput301-gambit/Gambit-events/pull/70) | Sprint 1 |
| Task | Task: Navigation shell and entry screens | Arien | Arien | 2 | [#64](https://github.com/cmput301-gambit/Gambit-events/issues/64) | [#80](https://github.com/cmput301-gambit/Gambit-events/pull/80) | Sprint 1 |
| Task | Task: App theme and shared components | Arien | Arien | 2 | [#65](https://github.com/cmput301-gambit/Gambit-events/issues/65) | [#74](https://github.com/cmput301-gambit/Gambit-events/pull/74), [#79](https://github.com/cmput301-gambit/Gambit-events/pull/79), [#86](https://github.com/cmput301-gambit/Gambit-events/pull/86) | Sprint 1 |
| 01.01.04 | See campsite summary: name, location, max occupancy, rating (shared campsite card component) | Arien | Noah | 2 | [#4](https://github.com/cmput301-gambit/Gambit-events/issues/4) | [#75](https://github.com/cmput301-gambit/Gambit-events/pull/75) | Sprint 1 |
| 01.01.03 | See a list of campsites based on my filters | Noah | Arien | 1 | [#3](https://github.com/cmput301-gambit/Gambit-events/issues/3) | [#72](https://github.com/cmput301-gambit/Gambit-events/pull/72) | Sprint 1 |
| 01.01.05 | See details of a campsite | Noah | Noah | 2 | [#5](https://github.com/cmput301-gambit/Gambit-events/issues/5) | [#80](https://github.com/cmput301-gambit/Gambit-events/pull/80) | **Sprint 2** |
| 02.01.01 | Register my campsite with the app (Campsite model, CampsiteRepository) | Avnil | Avnil | 3 | [#18](https://github.com/cmput301-gambit/Gambit-events/issues/18) | [#71](https://github.com/cmput301-gambit/Gambit-events/pull/71) | Sprint 1 |
| 02.01.02 | Provide campsite details (name, location, amenities, occupancy, map, image, tags) | Avnil | Avnil | 5 | [#19](https://github.com/cmput301-gambit/Gambit-events/issues/19) | [#71](https://github.com/cmput301-gambit/Gambit-events/pull/71), [#122](https://github.com/cmput301-gambit/Gambit-events/pull/122) | **Sprint 4** |
| Task | Spike: Automatic lottery draw | Karl | Karl | 1 | [#66](https://github.com/cmput301-gambit/Gambit-events/issues/66) | [[Automatic Lottery Draw Spike]] | Sprint 1 |
| Task | Spike: Lottery win/lose notifications | Yousif | Yousif | 1 | [#67](https://github.com/cmput301-gambit/Gambit-events/issues/67) | [[Notification Spike]] | Sprint 1 |

## Sprint 2

**Dates:** Oct 29 to Nov 6, 2026  
**Goal:** Finish the stories planned for the Part 3 halfway checkpoint (due Nov 6).

| Story | Title | Planned for | Done by | Points | Issue | Pull requests | Finished in |
|---|---|---|---|---|---|---|---|
| 02.05.01 | System automatically draws winners after the registration period ends | Muhanad | Muhanad | 5 | [#31](https://github.com/cmput301-gambit/Gambit-events/issues/31) | [#97](https://github.com/cmput301-gambit/Gambit-events/pull/97) | Sprint 2 |
| 01.06.01 | View a list of my active reservations | Arien | Arien | 1 | [#15](https://github.com/cmput301-gambit/Gambit-events/issues/15) | [#108](https://github.com/cmput301-gambit/Gambit-events/pull/108) | **Sprint 3** |
| 01.07.01 | Cancel my campsite reservation | Arien | Arien | 1 | [#17](https://github.com/cmput301-gambit/Gambit-events/issues/17) | [#108](https://github.com/cmput301-gambit/Gambit-events/pull/108) | **Sprint 3** |
| 02.03.01 | View a list of my campsites | Arien | Avnil | 2 | [#23](https://github.com/cmput301-gambit/Gambit-events/issues/23) | [#99](https://github.com/cmput301-gambit/Gambit-events/pull/99) | Sprint 2 |
| 01.01.01 | Search for campsites | Noah | Noah | 2 | [#1](https://github.com/cmput301-gambit/Gambit-events/issues/1) | [#72](https://github.com/cmput301-gambit/Gambit-events/pull/72) | **Sprint 1** |
| 01.01.02 | Filter campsites by location, date and number of guests | Noah | Noah | 1 | [#2](https://github.com/cmput301-gambit/Gambit-events/issues/2) | [#72](https://github.com/cmput301-gambit/Gambit-events/pull/72), [#92](https://github.com/cmput301-gambit/Gambit-events/pull/92) | Sprint 2 |
| 01.01.06 | Join an active lottery from the campsite details screen | Noah | Noah | 2 | [#6](https://github.com/cmput301-gambit/Gambit-events/issues/6) | [#92](https://github.com/cmput301-gambit/Gambit-events/pull/92) | Sprint 2 |
| 01.02.01 | Join the waiting list for a campsite lottery | Noah | Noah | 2 | [#7](https://github.com/cmput301-gambit/Gambit-events/issues/7) | [#92](https://github.com/cmput301-gambit/Gambit-events/pull/92) | Sprint 2 |
| 01.02.02 | Leave the waiting list for a campsite lottery (WaitingList, LotteryRepository update) | Noah | Noah | 1 | [#8](https://github.com/cmput301-gambit/Gambit-events/issues/8) | [#92](https://github.com/cmput301-gambit/Gambit-events/pull/92), [#97](https://github.com/cmput301-gambit/Gambit-events/pull/97) | Sprint 2 |
| 01.07.03 | Update name, email and phone on my profile | Noah | Arien | 2 | [#49](https://github.com/cmput301-gambit/Gambit-events/issues/49) | [#85](https://github.com/cmput301-gambit/Gambit-events/pull/85), [#92](https://github.com/cmput301-gambit/Gambit-events/pull/92) | Sprint 2 |
| 02.01.03 | Update details about my campsite | Avnil | Avnil | 2 | [#20](https://github.com/cmput301-gambit/Gambit-events/issues/20) | [#82](https://github.com/cmput301-gambit/Gambit-events/pull/82) | Sprint 2 |
| 02.01.04 | View details of my campsite | Avnil | Avnil | 1 | [#21](https://github.com/cmput301-gambit/Gambit-events/issues/21) | [#99](https://github.com/cmput301-gambit/Gambit-events/pull/99) | Sprint 2 |
| 03.04.01 | Admin browses campsites | Avnil | Avnil | 2 | [#60](https://github.com/cmput301-gambit/Gambit-events/issues/60) | [#94](https://github.com/cmput301-gambit/Gambit-events/pull/94) | Sprint 2 |
| 01.04.03 | Decline a reservation after winning (marks the winner as declined on the Lottery) | Karl | Karl | 1 | [#13](https://github.com/cmput301-gambit/Gambit-events/issues/13) | [#89](https://github.com/cmput301-gambit/Gambit-events/pull/89) | Sprint 2 |
| 02.04.01 | List my campsite in a lottery for a certain period (Lottery model, LotteryRepository) | Karl | Karl | 5 | [#24](https://github.com/cmput301-gambit/Gambit-events/issues/24) | [#77](https://github.com/cmput301-gambit/Gambit-events/pull/77), [#81](https://github.com/cmput301-gambit/Gambit-events/pull/81), [#118](https://github.com/cmput301-gambit/Gambit-events/pull/118) | **Sprint 4** |
| 02.04.03 | Set a registration period | Karl | Karl | 2 | [#26](https://github.com/cmput301-gambit/Gambit-events/issues/26) | [#77](https://github.com/cmput301-gambit/Gambit-events/pull/77), [#118](https://github.com/cmput301-gambit/Gambit-events/pull/118) | **Sprint 4** |
| 02.04.04 | Set a booking period | Karl | Karl | 2 | [#27](https://github.com/cmput301-gambit/Gambit-events/issues/27) | [#77](https://github.com/cmput301-gambit/Gambit-events/pull/77) | **Sprint 1** |
| 02.04.05 | Set the number of lottery winners | Karl | Karl | 1 | [#28](https://github.com/cmput301-gambit/Gambit-events/issues/28) | [#77](https://github.com/cmput301-gambit/Gambit-events/pull/77) | **Sprint 1** |
| 01.03.01 | Receive a notification when I win the lottery | Yousif | Yousif | 2 | [#9](https://github.com/cmput301-gambit/Gambit-events/issues/9) | [#73](https://github.com/cmput301-gambit/Gambit-events/pull/73), [#90](https://github.com/cmput301-gambit/Gambit-events/pull/90), [#93](https://github.com/cmput301-gambit/Gambit-events/pull/93) | Sprint 2 |
| 01.03.02 | Receive a notification when I lose the lottery | Yousif | Yousif | 2 | [#10](https://github.com/cmput301-gambit/Gambit-events/issues/10) | [#73](https://github.com/cmput301-gambit/Gambit-events/pull/73), [#90](https://github.com/cmput301-gambit/Gambit-events/pull/90), [#93](https://github.com/cmput301-gambit/Gambit-events/pull/93) | Sprint 2 |
| 01.04.01 | If I win, see available dates I can reserve | Yousif | Yousif | 1 | [#11](https://github.com/cmput301-gambit/Gambit-events/issues/11) | [#103](https://github.com/cmput301-gambit/Gambit-events/pull/103) | Sprint 2 |
| 01.05.01 | Receive confirmation of my reservation (Reservation model, ReservationRepository, double-booking transaction; pair with Firestore & Models) | Yousif | Yousif | 3 | [#14](https://github.com/cmput301-gambit/Gambit-events/issues/14) | [#102](https://github.com/cmput301-gambit/Gambit-events/pull/102), [#103](https://github.com/cmput301-gambit/Gambit-events/pull/103), [#105](https://github.com/cmput301-gambit/Gambit-events/pull/105) | Sprint 2 |
| 02.09.01 | View the entrants on my lottery waitlist | Yousif | Yousif | 2 | [#37](https://github.com/cmput301-gambit/Gambit-events/issues/37) | [#95](https://github.com/cmput301-gambit/Gambit-events/pull/95) | Sprint 2 |
| 03.01.01 | Admin removes registered campsites | Yousif | Yousif | 2 | [#57](https://github.com/cmput301-gambit/Gambit-events/issues/57) | [#98](https://github.com/cmput301-gambit/Gambit-events/pull/98) | Sprint 2 |
| Task | Update the wiki to include part 3 components |  |  | 2 |  |  | Sprint 2 |

## Sprint 3

**Dates:** Nov 19 to Nov 25, 2026  
**Goal:** First half of the Part 4 stories.

| Story | Title | Planned for | Done by | Points | Issue | Pull requests | Finished in |
|---|---|---|---|---|---|---|---|
| Task | Task: Lock down Firestore security rules (test mode expires) | Muhanad | Muhanad | 2 |  |  | Sprint 3 |
| 01.08.01 | Delete my profile (cascade: waitlists, reservations, notifications) | Muhanad | Muhanad | 2 | [#50](https://github.com/cmput301-gambit/Gambit-events/issues/50) | [#117](https://github.com/cmput301-gambit/Gambit-events/pull/117) | Sprint 3 |
| 03.02.01 | Admin removes profiles (reuses the 01.08.01 cascade delete) | Muhanad | Muhanad | 2 | [#58](https://github.com/cmput301-gambit/Gambit-events/issues/58) | [#117](https://github.com/cmput301-gambit/Gambit-events/pull/117) | Sprint 3 |
| 03.03.01 | Admin removes images | Muhanad | Muhanad | 2 | [#59](https://github.com/cmput301-gambit/Gambit-events/issues/59) | [#128](https://github.com/cmput301-gambit/Gambit-events/pull/128) | **Sprint 4** |
| 03.06.01 | Admin browses uploaded images (Image model, ImageRepository) | Muhanad | Muhanad | 2 | [#43](https://github.com/cmput301-gambit/Gambit-events/issues/43) | [#128](https://github.com/cmput301-gambit/Gambit-events/pull/128) | **Sprint 4** |
| 01.06.02 | View a list of my past reservations | Arien | Arien | 1 | [#16](https://github.com/cmput301-gambit/Gambit-events/issues/16) | [#121](https://github.com/cmput301-gambit/Gambit-events/pull/121) | **Sprint 4** |
| 02.07.01 | Owner views a list of active reservations (shared reservation list component) | Arien | Arien | 2 | [#33](https://github.com/cmput301-gambit/Gambit-events/issues/33) | [#115](https://github.com/cmput301-gambit/Gambit-events/pull/115) | Sprint 3 |
| 02.07.02 | Owner views a list of past reservations | Arien | Arien | 1 | [#34](https://github.com/cmput301-gambit/Gambit-events/issues/34) | [#119](https://github.com/cmput301-gambit/Gambit-events/pull/119) | **Sprint 4** |
| 02.07.03 | Owner views a list of cancelled reservations | Arien | Arien | 1 | [#35](https://github.com/cmput301-gambit/Gambit-events/issues/35) | [#119](https://github.com/cmput301-gambit/Gambit-events/pull/119) | **Sprint 4** |
| Task | Spike: QR code generate and scan | Noah | Noah | 1 |  |  | Sprint 3 |
| Task | Task: Sprint 3 and 4 wiki pages; assign GitHub issues to the people actually doing them | Noah | Noah | 1 |  |  | Sprint 3 |
| 01.10.01 | Opt out of receiving notifications (settings toggle on User.notificationsEnabled) | Noah | Noah | 1 | [#52](https://github.com/cmput301-gambit/Gambit-events/issues/52) | [#92](https://github.com/cmput301-gambit/Gambit-events/pull/92) | **Sprint 2** |
| 01.13.01 | Give a rating for a campsite (CampsiteRating; feeds the summary card) | Noah | Noah | 2 | [#55](https://github.com/cmput301-gambit/Gambit-events/issues/55) | [#109](https://github.com/cmput301-gambit/Gambit-events/pull/109) | Sprint 3 |
| 02.02.01 | System generates a unique QR code linking to the campsite details | Noah | Yousif | 3 | [#22](https://github.com/cmput301-gambit/Gambit-events/issues/22) | [#139](https://github.com/cmput301-gambit/Gambit-events/pull/139) | **Sprint 4** |
| 02.06.01 | Owner views the currently booked dates for my campsite | Avnil | Avnil | 2 | [#32](https://github.com/cmput301-gambit/Gambit-events/issues/32) | [#112](https://github.com/cmput301-gambit/Gambit-events/pull/112) | Sprint 3 |
| 02.04.02 | List multiple campsites in one lottery for a period | Karl | Karl | 3 | [#25](https://github.com/cmput301-gambit/Gambit-events/issues/25) | [#118](https://github.com/cmput301-gambit/Gambit-events/pull/118) | **Sprint 4** |
| 02.04.06 | Update my campsite lottery listing | Karl | Karl | 2 | [#29](https://github.com/cmput301-gambit/Gambit-events/issues/29) | [#118](https://github.com/cmput301-gambit/Gambit-events/pull/118) | **Sprint 4** |
| 02.04.07 | Optionally set a capacity for the lottery waitlist | Karl | Karl | 2 | [#30](https://github.com/cmput301-gambit/Gambit-events/issues/30) | [#118](https://github.com/cmput301-gambit/Gambit-events/pull/118) | **Sprint 4** |
| 01.05.02 | Receive reservation by notification or downloadable CSV (shared CSV export) | Yousif | Noah | 2 | [#56](https://github.com/cmput301-gambit/Gambit-events/issues/56) | [#114](https://github.com/cmput301-gambit/Gambit-events/pull/114) | Sprint 3 |
| 02.10.01 | Owner sends notifications to entrants on the lottery waitlist | Yousif | Yousif | 3 | [#38](https://github.com/cmput301-gambit/Gambit-events/issues/38) | [#132](https://github.com/cmput301-gambit/Gambit-events/pull/132) | **Sprint 4** |
| 02.12.01 | Owner messages a user reserving their campsite (Message model, MessageRepository) | Yousif | Yousif | 3 | [#41](https://github.com/cmput301-gambit/Gambit-events/issues/41) | [#110](https://github.com/cmput301-gambit/Gambit-events/pull/110), [#113](https://github.com/cmput301-gambit/Gambit-events/pull/113) | **Sprint 4** |

## Sprint 4

**Dates:** Nov 26 to Nov 30, 2026  
**Goal:** Second half of the Part 4 stories, and the UI restyle the TA asked for.

| Story | Title | Planned for | Done by | Points | Issue | Pull requests | Finished in |
|---|---|---|---|---|---|---|---|
| 03.05.01 | Admin browses profiles | Muhanad | Muhanad | 2 | [#42](https://github.com/cmput301-gambit/Gambit-events/issues/42) | [#117](https://github.com/cmput301-gambit/Gambit-events/pull/117) | **Sprint 3** |
| 03.07.01 | Admin removes campsite owners who violate policy (cascade: campsites, lotteries) | Muhanad | Muhanad | 3 | [#44](https://github.com/cmput301-gambit/Gambit-events/issues/44) | [#117](https://github.com/cmput301-gambit/Gambit-events/pull/117) | **Sprint 3** |
| 03.08.01 | Admin reviews logs of all notifications (screen over NotificationRepository.observeAll) | Muhanad | Muhanad | 2 | [#45](https://github.com/cmput301-gambit/Gambit-events/issues/45) | [#142](https://github.com/cmput301-gambit/Gambit-events/pull/142) | Sprint 4 |
| 03.09.01 | As an admin, I want to remove campsite ratings that violate app policy. | Muhanad | Muhanad | 2 | [#116](https://github.com/cmput301-gambit/Gambit-events/issues/116) | [#117](https://github.com/cmput301-gambit/Gambit-events/pull/117) | **Sprint 3** |
| 03.10.01 | As an admin, I want to remove campsite reviews that violate app policy. | Muhanad | Muhanad | 1 | [#141](https://github.com/cmput301-gambit/Gambit-events/issues/141) | [#117](https://github.com/cmput301-gambit/Gambit-events/pull/117) | **Sprint 3** |
| 03.11.01 | Admin can also be a campsite owner and/or entrant (User role composition) | Muhanad | Muhanad | 3 | [#46](https://github.com/cmput301-gambit/Gambit-events/issues/46) | [#117](https://github.com/cmput301-gambit/Gambit-events/pull/117) | **Sprint 3** |
| 03.12.01 | Admin reviews logs of all owner-to-entrant messages (same log component; needs Message model from 02.12.01) | Muhanad | Muhanad | 2 | [#47](https://github.com/cmput301-gambit/Gambit-events/issues/47) | [#143](https://github.com/cmput301-gambit/Gambit-events/pull/143) | Sprint 4 |
| Task | Fixing UI: Per request, UI is being fixed throughout the app starting with Home Page & Search Engine. | Arien, Noah, Muhanad, Avnil | Arien, Noah, Muhanad, Avnil | 3 | [#126](https://github.com/cmput301-gambit/Gambit-events/issues/126) | [#129](https://github.com/cmput301-gambit/Gambit-events/pull/129), [#130](https://github.com/cmput301-gambit/Gambit-events/pull/130), [#144](https://github.com/cmput301-gambit/Gambit-events/pull/144), [#145](https://github.com/cmput301-gambit/Gambit-events/pull/145), [#149](https://github.com/cmput301-gambit/Gambit-events/pull/149), [#150](https://github.com/cmput301-gambit/Gambit-events/pull/150), [#153](https://github.com/cmput301-gambit/Gambit-events/pull/153), [#154](https://github.com/cmput301-gambit/Gambit-events/pull/154), [#157](https://github.com/cmput301-gambit/Gambit-events/pull/157), [#158](https://github.com/cmput301-gambit/Gambit-events/pull/158), [#161](https://github.com/cmput301-gambit/Gambit-events/pull/161) | Sprint 4 |
| 01.08.02 | As an entrant, I want to add, update, or remove my profile image. | Noah | Noah | 2 | [#127](https://github.com/cmput301-gambit/Gambit-events/issues/127) | [#134](https://github.com/cmput301-gambit/Gambit-events/pull/134) | Sprint 4 |
| 01.11.01 | See the app policy and guidelines (fill in the existing placeholder screen) | Noah | Noah | 2 | [#53](https://github.com/cmput301-gambit/Gambit-events/issues/53) | [#152](https://github.com/cmput301-gambit/Gambit-events/pull/152) | Sprint 4 |
| 01.12.01 | View campsite details by scanning the promotional QR code | Noah | Karl | 3 | [#54](https://github.com/cmput301-gambit/Gambit-events/issues/54) | [#147](https://github.com/cmput301-gambit/Gambit-events/pull/147) | Sprint 4 |
| 01.14.01 | As an entrant, I want to message the campsite owner for a reservation that I have. | Noah | Yousif | 3 | [#123](https://github.com/cmput301-gambit/Gambit-events/issues/123) | [#124](https://github.com/cmput301-gambit/Gambit-events/pull/124) | Sprint 4 |
| 01.13.02 | As an entrant, I want to post a review for a campsite. | Avnil | Avnil | 2 | [#125](https://github.com/cmput301-gambit/Gambit-events/issues/125) | [#138](https://github.com/cmput301-gambit/Gambit-events/pull/138) | Sprint 4 |
| 02.04.08 | As a campsite owner, I want be able to list multiple campsites with other campsite owners in a lottery for a certain period. | Avnil | Avnil | 5 | [#135](https://github.com/cmput301-gambit/Gambit-events/issues/135) | [#148](https://github.com/cmput301-gambit/Gambit-events/pull/148) | Sprint 4 |
| 02.08.01 | Owner rejects a reservation (pair with Notifications & Booking for the entrant notice) | Avnil | Avnil | 3 | [#36](https://github.com/cmput301-gambit/Gambit-events/issues/36) | [#136](https://github.com/cmput301-gambit/Gambit-events/pull/136) | Sprint 4 |
| 02.11.01 | Entrants confirm they read the campsite rules before confirming a reservation | Avnil | Avnil | 2 | [#40](https://github.com/cmput301-gambit/Gambit-events/issues/40) | [#133](https://github.com/cmput301-gambit/Gambit-events/pull/133) | Sprint 4 |
| 01.04.02 | Winner of a multi-campsite lottery chooses campsite and dates (pair with Notifications & Booking) | Karl | Karl | 2 | [#12](https://github.com/cmput301-gambit/Gambit-events/issues/12) | [#140](https://github.com/cmput301-gambit/Gambit-events/pull/140) | Sprint 4 |
| 01.07.02 | Receive cancellation confirmation by notification or downloadable CSV | Yousif | Noah | 2 | [#48](https://github.com/cmput301-gambit/Gambit-events/issues/48) | [#120](https://github.com/cmput301-gambit/Gambit-events/pull/120) | Sprint 4 |
| 02.10.02 | Owner views a list of all notifications they have sent | Yousif | Yousif | 2 | [#39](https://github.com/cmput301-gambit/Gambit-events/issues/39) | [#137](https://github.com/cmput301-gambit/Gambit-events/pull/137) | Sprint 4 |
