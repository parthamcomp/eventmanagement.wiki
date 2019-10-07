## Welcome to Meraki Event Management!

You have that perfect party in mind, but do you have the perfect venue set? If not, then we can help.

Meraki is a one-stop-shop for all your event venue needs. This is a platform dedicated to finding a home for your celebration close to you. You can browse through lists of places and compare, review and also book them according to your needs making the entire process much more hassle-free.

### How It Works

For this application, we are using the MERN stack. For our API needs, we have incorporated the Google Places API to get the list of places off to the visitor according to the search term entered by them in the search bar. The front-end react code **does not** directly call the third party API (Google API). Instead we have created our own service - using node js in combination with express - which makes calls and refactors the response returned by google, as per react front end requirements. 

Please click on **SEARCH** option to get redirected to the event property search page.

The end point we call when user searches for a particular place is - 
`https://meraki-backend-wbdv.herokuapp.com/api/places?search=YOUR_SEARCH_QUERY` 
which internally calls google at

`https://maps.googleapis.com/maps/api/place/findplacefromtext/json?input=Sheraton&inputtype=textquery&fields=photos,formatted_address,name,rating,opening_hours&key=YOUR_API_KEY
`

![](https://media.github.ccs.neu.edu/user/4293/files/10a87f00-a9ba-11e9-8b98-73e4c30e21a4)

* As we can see here, sending this query off will return us details about the matching places like name, and address. which we can then present to the user in an easily digestible manner using interactive cards for each of the places that match the search term. The user can then further interact with the location of their choice from the list by clicking on the Learn More button and view more details about the place.

* Once the user clicks on the Learn More button, we then hit the Google Places API again (via our node service) with the following query.
`https://meraki-backend-wbdv.herokuapp.com/api/details?placeId=YOUR_PLACE_ID` which internally calls 
`https://maps.googleapis.com/maps/api/place/details/json?placeid=ChIJrTLr-GyuEmsRBfy61i59si0&key=YOUR_API_KEY
`

* Here in the details section, we are then returned much more information about the venue e.g. the full name, complete address, photos, reviews, etc. which is then presented to the user in a different page. From here, the user can also view the rating of the place that the API returns to us and the reviews on the Meraki platform itself (where applicable), in addition to the reviews that we receive from the API. The visitor can then also book the place after entering the relevant details about themselves and their event. 

* The platform will also have a social aspect to it, part of which will be the reviews from the Meraki community. Aside from that, they can also follow other users and this allows them access to their events and the venues they have booked for them. This feature should help the user make better choices while selecting their own place, based on their social circle within the platform. However, if a user wants to keep their event private so that their followers cannot view it, they have the option to do that as well.

Here is the link to the web application hosted on Heroku: [Meraki Event Management](<https://merkai-events.herokuapp.com/>)