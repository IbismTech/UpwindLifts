# Upwind Lifts

Car-swap board for downwind kiters (and wingers, SUPers…). Everyone meets at the end of the run, leaves a car, drives together to the start, kites back, then uses the car they left to fetch the other one.

- **Spots first:** "Find downwinders near me" uses the phone's location, or pick from the list. Add new runs in `window.SPOTS` near the bottom of `index.html`.
- **I'm doing the run:** post a meeting time and how flexible you are (1 min – 1 hr). Runs within both people's flexibility are suggested, and you join with one tap. 2+ cars = good to go.
- **Bludge a lift:** small secondary option for people with no car; they can ask to tag along on a run.
- **Sponsor ads:** add local businesses in `window.ADS` (a placeholder shows until then).
- **Data:** Firebase Firestore (free tier), anonymous sign-in, no accounts. `firestore.rules` = security rules. With no Firebase config it runs in local demo mode.
