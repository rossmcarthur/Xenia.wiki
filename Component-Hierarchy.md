# General
## App 
 * NavBar
 * Main Page
 * Footer
 * SearchContainer

# Session Form:
## `SessionFormContainer` + `SessionForm`  
    * Route: `/login` or `/signup`

# Bookings Index:
## `BookingsContainer` + `BookingIndex`
    * Route: `/users/:userId/bookings/`
    * State: `entities[:bookings]`

## `BookingIndexItem`
    * State: `entities[:bookings][:id]`

# Profile:
## `ProfileContainer` + `ProfileDisplay`
    * Route: `/users/:userId`
    * State: `entities[:session][:currentuserDisplay]`

# Spot Show:
## `SpotIndexContainer` + `SpotIndex`
    * Route: `/`
    * State: `entities[:spots]

## `SpotIndexItem`
    * State: `spots[:id]`

## `SpotDetailContainer` + `SpotDetail`
    * Route: `/spots/:spotId
    * State: `entities[:spots]
 

# Reviews
## `ReviewIndexContainer` + `ReviewIndex`
    * Route: `/spots/:spotId`
    * State: `entities[:reviews]

## `ReviewIndexItem`
    * State: `reviews[:id]`





 