Until last week I had been using various IP fetching paid services or creating a backend server to get a users geographical location. Thankfully I stumbled across a Native Javascript Geolocation API in `Javascript: The Definitive Guide by David Flanagan` which is completely free. With the users permission it allows you to get the users geographical location (longitude and latitude).

To get a users geographical location use:

`navigator.geolocation?.getCurrentPosition(success, error, options)`

If successful it will returns an object where you can get the users long and lat of the user.

It's even possible to track a user as they change location:

`navigator.geolocation?.watchPosition(success, error, options)`

Within the options object you can pass in `enableHighAccuracy: true` for better geographic accuracy. Although without this it still did get my address correctly.

The location object does not provide additional location details such as country/region. For that you could use googles geolocation API.

For E-commerce stores there are quite a few cool features that could be built using this API:

- Content localisation (e.g. allbirds.com)
- Delivery app (e.g. uber)
- Directions to store (see example [here](https://hasanarmstrong.com/pages/cool-js-for-e-commerce))

Resources:

https://developer.mozilla.org/en-US/docs/Web/API/Geolocation

https://www.amazon.co.uk/JavaScript-Definitive-Guide-David-Flanagan/dp/1491952024

https://developers.google.com/maps/documentation/javascript/examples/map-geolocation

