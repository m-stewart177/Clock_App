### Notes on clock api design

#### Users
* Clock user
  * Looks at clock to see the current time
  * May wish to adjust colours of the clock display
  * May wish to adjust daylight savings time
* Environment Watcher
  * Interested in the sensors provided
  * May wish to see current sensor readings
  * May wish to review past sensor trends
  * May wish to enable/disable sensors
  * May wish to control aggregation of sensor data

#### Api functions
* Time Operations
  * GET current time
  * *GET Daylight Savings*
  * *Set clock to current time*
* Clock configuration
  * Colour setting for:
  * Markers - fixed colour
  * Hour "hand" - fixed colour
  * Minute "hand" - fixed colour
  * "Cardinal" markers (12, 3, 6, 9)
    * Fixed colour
    * Colour dependent on sensor
      * Temperature
      * Pressure
      * Humidity
      * Air quality
    * Operations
      * GET configuration
      * POST configuration
  * Colours for sensor dependency
    * Minimum value 
    * Minimum colour (used when sensor <= minimum)
    * Optimal lower value
    * Optimal higher value
    * Optimal colour (used between lower and higher values)
    * Maximum value
    * Maximum colour (used when sensor >= maximum)
    * Between Minimum and optimal lower mix colours
    * Between optimal higher and maximum mix colours
    * Operattions
      * GET configuration
      * POST configuration
  * Active sensors
    * Temperature
    * Pressure
    * Humidity
    * Air quality
    * GET configuration
    * POST configuration
  * Sensor logging
    * Interval(s)
      * Short term (10 min)
      * Long term (1 hour)
      * Transition interval (1 day?)
    * Log size
    * Operations
      * GET configuration
      * POST configuration
* Sensor readings
  * Current readings
    * GET readings
      * Query parameter - sensor(s)
  * Logged values
    * Timestamp from
      * Query parameter
    * Timestamp to
      * Query parameter
    * Sensor to read
      * Query parameter
    * GET logged values