# Frontend Routes

* `/`
  * `Splash`
  * `SplashFooter`
  * `SplashNavbar`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/auth`
  * `Footer`
  * `Navbar`
    * `Search`
    * `SearchResults`
  * `/auth/users/:userId`
    * `DashboardMain`
    * `DashboardSidebar`
      * `Portfolio`
      * `Watchlist`
  * `/auth/securities/:securityId`
    * `SecurityMain`
    * `OrderForm`
  * `/auth/watchlists/:watchlist`
    * `WatchlistMain`
      * `WatchlistTable`
    * `WatchlistSidebar`