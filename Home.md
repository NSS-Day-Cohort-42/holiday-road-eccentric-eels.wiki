#### Eccentric Eels present...
# Holiday Road
_Sponsored by The National Parks Service_
& Brittany

This application allows users, namely Brittany, to build itineraries for their trips to National Parks.

**Feature Requirements**
<details>
<summary> \- [ ] Three dropdown menus </summary>
<p> \- [ ] National Park </p>
<p> \- [ ] Bizarrie </p>
<p> \- [ ] Eatery </p>
</details>
<summary> /- [ ] Itinerary Preview Container </summary>
<summary> </summary>
<summary> </summary>

- [ ] Three dropdown menus
    - [ ] National Park
    - [ ] Bizarrie
    - [ ] Eatery
- [ ] Itinerary Preview Container
    - [ ] National Park Section
        - [ ] National Park that was chosen
        - [ ] A _Details_ `<button>`
            - [ ] `.onClick`: Displays `<dialog>` box w 'more info'
        - [ ] 5 Day Forecast for location
    - [ ] Bizarrie Section
        - [ ] Bizarrie that was chosen
        - [ ] A _Details_ `<button>`
            - [ ] `.onClick`: Displays `<dialog>` box w 'more info'
    - [ ] Eatery Section
         - [ ] Eatery that was chosen
         - [ ] A _Details_ `<button>`
             - [ ] `.onClick`: Displays `<dialog>` box w 'more info'
    - [ ] Save Itinerary `<button>` 
          - [ ] `disabled`: Default state.
          - [ ] `enabled`: Conditional state; if(park && bizarrie && eatery === chosen)
          - [ ] `onClick` => User's choices are saved to local json-server API as an `itineraryObject`
- [ ] An aside bar (right) displaying the saved itineraries.


