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
  * `videoIndex`
    * `videoIndexItem`
* `/profiles`
  * `profileIndex`
    * `profileIndexItem`
* `/profile/manage`
  * `profileForm`
* `/browse/shows`
  * `showIndex`
    * `showIndexItem`
* `/browse/movies`
  * `movieIndex`
    * `movieIndexItem`
* `/browse/my-list`
  * `listVideoIndex`
    * `listVideoIndexItem`