## Frontend Routes
Our components are organized as follows:

* `Root`
    * `App`
        * `Header`
        * `NavBar`
        * (main component goes here)
        * `Footer`

* The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/login`
  * `loginFormContainer`
* `/signup`
  * `SignupFormContainer`

* `/products`
    * `ProductIndexContainer`
        * `ProductIndexItem`
* `/products/:productName`
    * `ProductShowContainer`
* `/cart/:id`
    * `cartShow`
      * `cartItemIndex`
        * `cartProductIndexItem`