#### Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`  
    * (main component goes here)
    * `Footer`

#### The following routes defined in `App` and will render between `NavBar` and `Footer`
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/browse`
  * `VideoIndex`
    * `VideoIndexItem`
* `/profiles`
  * `ProfileIndex`
    * `ProfileIndexItem`
* `/profile/manage`
  * `ProfileForm`
* `/browse/shows` //I may use just one for shows and movies
  * `ShowIndex`   
    * `ShowIndexItem`
* `/browse/movies` //I may use just one for shows and movies
  * `MovieIndex`
    * `MovieIndexItem`
* `/browse/my-list`
  * `ListVideoIndex`
    * `ListVideoIndexItem`