# Upwind Lifts

Car-swap board for downwinders (kiting, foiling, paddling). Everyone meets at the finish carpark, leaves a car, drives together to the start, rides back, then uses the car they left to fetch the other one.

- **Spots:** "Find downwinders near me" or pick from the list. Built-ins in `window.SPOTS`; the crew can add more in the app.
- **Sport:** each person picks kiting / foiling / paddling; runs are matched within the same sport (toggle to see all).
- **I'm doing the run:** post a meeting time + flexibility (1 min – 1 hr); matching runs are suggested; 2+ cars = good to go.
- **Can't ride but can run people down:** offer a shuttle with seats; anyone grabs a seat (no car swap needed).
- **Bludge a lift:** small option for people with no car.
- **Run chat**, **profile photos** (face or car), **push alerts** via the free ntfy app.
- **Wind:** hourly forecast (knots) from Open-Meteo for the meeting carpark, plus each day's peak and the forecast at each run's time.
- **Pictures:** set `window.IMAGES` (logo, kite, foil, paddle) to your own image files.
- **Sponsor ads:** `window.ADS`.
- **Data:** Firebase Firestore (free tier), anonymous sign-in. `firestore.rules` = security rules. No Firebase config = local demo mode.
