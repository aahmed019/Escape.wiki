## Location-based games and questions
Every game and every single question is locked to a certain location based on latitude and longitude. This means that games cannot be started until the player is within a certain distance from the designated starting location. Furthermore, the **ANSWER** portion for each question will not be available until the player is within a certain distance of that question's location.

The initial maximum distance from target is set to be **30 meters** away from target.

The geo-location functionality is handled by default Geolocation API which can be found [HERE](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).
* For the games themselves, the geolocation function is called within the `startGame()`.
* For the questions, it is called within `componentDidUpdate()`.

### How it works
* It first calls `await navigator.geolocation.watchPosition(success, error, { enableHighAccuracy: true });` to start watching the player's current location.
   - This returns an object with `latitude and longitude` 
* Then `getDistanceFromLatLonInKm()` is called to convert the longitude and latitude into distance in KM.
   - This is a helper function that is found in `/component/Game/util.js`
* Distance is then compared to see if it is within 30 meters of the target
   - If so
       - `setState()` is called to change `gameStart` to **1** which begins the game
       - `navigator.gelocation.clearWatch()` is called to stop watching for location
   - If not
       - keep watching for player's location


