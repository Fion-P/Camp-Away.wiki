### Components are: 
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

### Routes
* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/camps`
  * `CampIndex`
    * `CampIndexItem`

* `/camp/:campId`
  * `CampShow`
    * `BookingCreateForm`
    * `ReviewCreateForm`
    * `ReviewIndex`

* `/users/:userId`
  * `ProfileComponent`
  * `BookingIndex`
    * `BookingIndexItem`
  * `BookingForm`
    * Update/Destroy
  * Only available to the current user