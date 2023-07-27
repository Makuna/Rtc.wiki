PCF8563Alarm is used to set the properties of the alarm.  

# Constructors

### PCF8563Alarm(uint8_t dayOfMonth,
        uint8_t hour,
        uint8_t minute,
        uint8_t dayOfWeek,
        uint8_t controlFlags)  
Construct an alarm settings object.  
_dayOfMonth_ - (1-31) the day of the month to match  
_hour_ - (1-24) the hour of the day to match  
_dayOfWeek_ - (0-6) the day of the week to match  
_controlFlags_ - a set of flags combined that define which of the above properties are used to match with the current time to trigger the alarm.  
* PCF8563AlarmControl_MinuteMatch - match the minutes 
* PCF8563AlarmControl_HourMatch - match the hour
* PCF8563AlarmControl_DayOfMonthMatch - match the day of the month
* PCF8563AlarmControl_DayOfWeekMatch - match the day of the week

# Methods
### uint8_t DayOfMonth()  
\<return\>, the day of the month
   
### uint8_t Hour()  
\<return\>, returns the hour, 24 hour format

### uint8_t Minute()
\<return\>, returns the minutes

### uint8_t DayOfWeek()  
\<return\>, the day of the week
   
### uint8_t ControlFlags()
\<return\>, returns the control flag value