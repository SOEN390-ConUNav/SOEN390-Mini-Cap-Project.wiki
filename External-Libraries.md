Analysis on external libraries, (pros, cons) and why we chose x apis.




## Google Oauth and google calendar
For this project we looked into using Google calendar API, which would force us to use Google Oauth in order to fetch the data of an user's Google calendar. We attempted a small proof of concept with oauth being fully handled on the backend but ran into a major roadblock regarding how the android simulator handles localhost calls and the security rules forced by Google for a Oauth setup. The proof of concept relvealed that we could not make localhost calls on while using the android simulator since it would resolve them as phone itself instead of the host machine, to get the sim to make a localhost call to the running backend we would have had to use the sims predefined IP address for the local machine. This made it that for the redirect URI of Google Oauth we were not able to use localhost since it would not reach the backend as intended and google does not allow for the redirect URI to contain a plain IP address.
Instead he had to pivot to using oauth from the frontend using react-native google oauth.

## Concordia OpenDataAPI

For the requirements of this project we had to chose between using Concordia's OpenDataAPI and Google Calendar in order to fetch the data related to course location in terms of the building and classroom. While looking at the way that Concordia's API handles the course schedules we realized that for a user centric experience it was not ideal. The user would've been required to know which was his next class and where in order to get his directions through the map. Compared to Google calendar which allows us to streamline the experience by given the user a button dedicated to getting his directions for the next calendar event on the map view without having to count on the user remembering his schedule.