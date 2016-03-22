![State diagram](https://docs.google.com/drawings/d/1cDx-28a8SFNG3AwbWo9ZmzBT6C1C0TvdzjwcgHdJGpM/pub?w=960&h=720)
### Reservations
## `POST /reservation`
- create new reservation with state `reserved`
- remove loc from free list of closest free spot
- add reservation id to corresponding spot

## `PUT /accept`
- change reservation to state `accepted`
- add reservation to /users/active[Driver|Host]Reservations

## `PUT /occupied`
- change reservationt to state `occupied`
- start occupied time for pricing purposes

## `PUT /finish`
- change reservation to state `finished`
- remove entry from activeHostReservations
- end occupied time for pricing purposes
- readd loc to the free list
- free up the spot

## `PUT /review`
- change reservation to state `reviewed`
- remove entry from activeDriverReservations
- add relevant review information to Spot

### Spots