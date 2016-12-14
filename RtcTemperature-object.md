RtcTemperature represents the temperature one object.  It is used to retrieve the temperature


# Constructors

### RtcTemperature(int8_t degrees, uint8_t fraction)  
Construct a temperature object from degrees (Celsius).  
_degrees_ - whole degrees Celsius  
_fraction_ - 1/100th of degree, the fractional part  

# Methods
### float AsFloat()  
\<return\>, the temperature as a float (23.25)  
   
### int8_t AsWholeDegrees()  
\<return\>, returns the whole degrees

### uint8_t GetFractional()
\<return\>, returns the fractional degrees in 1/100th of a degree   