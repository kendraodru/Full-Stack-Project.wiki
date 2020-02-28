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
  * `LoginForm`
* `/signup`
  * `SignupForm`

* `/products`
    * `ProductIndex`
        * `ProductIndexItem`
* `/products/:productName`
    * `ProductShow`
* `/cart/:id`
    * `cartIndex`
      * `cartItemIndex`
        * `cartProductIndexItem`