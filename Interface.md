### Notes on clock api design

#### Users
* Clock user
  * Looks at clock to see the current time
  * May wish to adjust colours of the clock display
  * May wish to adjust daylight savings time
  * May wish to change time zone

#### Api functions
* Clock Operations
  * GET current time
  * *GET Daylight Savings*
  * *PUT/POST All clock settings
  * *PUT clock to current time*
  * *PUT daylight savings mode*
  * *PUT time zone*
* Display configuration
  * Colour setting for:
    * Markers - fixed colour
    * Hour "hand" - fixed colour
    * Minute "hand" - fixed colour
    * "Cardinal" markers (12, 3, 6, 9)
      * Fixed colour
      * Colour dependent on sensor
        * Temperature
      * Operations
        * GET configuration
        * PUT configuration
  * Colours for temperature dependency
    * Minimum value 
    * Minimum colour (used when sensor <= minimum)
    * Optimal lower value
    * Optimal higher value
    * Optimal colour (used between lower and higher values)
    * Maximum value
    * Maximum colour (used when sensor >= maximum)
    * Between Minimum and optimal lower mix colours
    * Between optimal higher and maximum mix colours
    * Operations
      * GET configuration
      * PUT configuration
  * Active sensors
    * Temperature
    * GET configuration
    * PUT configuration
