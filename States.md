![State diagram](https://docs.google.com/drawings/d/1cDx-28a8SFNG3AwbWo9ZmzBT6C1C0TvdzjwcgHdJGpM/pub?w=960&h=720)

## `POST /reservation`
- create new reservation with state `reserved`
- remove loc from free list of closest free spot
- add reservation id to corresponding spot

## `PUT /accept`
- change reservation to state `accepted`
- 