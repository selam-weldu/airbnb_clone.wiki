## Frontend Routes
Components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (Components go here)
    * `Footer`

The following routes, defined in App, will render components between `NavBar` and `Footer`:

* `/`
  * Splash

* `/login`
  * LoginForm

* `/signup`
  * SignupForm
______________________

* `/users/:userId`
  * UserProfileComponent

________________________

* `/spots`
  * `SpotsIndex`
     * SpotIndexElement
     * MapComponent

* `/spots/:spotId`
  * SpotShowComponent

* `/spots/:spotId/review`
  * ReviewFormComponent

* `/spots/:spotId/booking`
  * BookingFormComponent

* `/spots/new`
   * CreateSpotFormComponent

* `/spots/:spotId/edit`
  * EditSpotFormComponent

________________________

* `/bookings`
  * BookingsIndexComponent
