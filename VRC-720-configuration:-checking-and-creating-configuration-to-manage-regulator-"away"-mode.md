### Goal

**To be able to manage regulator "away" (absence) mode via ebusd and have the same functionality as interacting physically with the regulator.**


### Description of the physical interaction with the regulator

On the regulator user could set "away" mode for:
- all heating zones + hot water circuit (HWC)
- selected individual heating zone

For "away" mode  the following parameters are available in the regulator during physical interaction:
- start date
- start time
- end date
- end time


### Description of the interaction through the native Vaillant app. 
For MyVaillant app behavior is the following:
- While activating "away" mode through the app it results in applying this mode for all currently present in the system heating zones and HWC, if also present) - no individual zones setting possible. *Needs to be confirmed, it' our assumption.
- User could not set mode start/end date/time.
- Away mode activated for exactly one year from the date of activation



### Regulator configuration parameters responsible for the "away" mode:

**EBUSD regulator config (15.CTLV2.csv) implementation: [see JonesPD repository](https://github.com/jonesPD/ebusd-configuration/blob/master/ebusd-2.1.x/en/vaillant/15.ctlv2.csv)**

_for heating zones (replace * with heating zone number)_

```
z*HolidayStartDate
z*HolidayEndDate
z*HolidayStartTime
z*HolidayEndTime
```

_for hot water circuit_

```
HwcHolidayStartDate
HwcHolidayEndDate
HwcHolidayStartTime
HwcHolidayEndTime
```

### Managing "away" mode using EBUSD

Turning "away" mode on/off is done independently for each heating zone / hot water circuit.
**To turn "away" mode on**
set the` EndDate/EndTime` later than `StatDate/StartTime` for the corresponding heating zone / hot water circuit. Note that  current date and current time of the regulator should be inside `StatDate/StartTime`...`EndDate/EndTime` range in order to turn on "away" mode. 

**To turn "away" mode off**
set the `EndDate/EndTime` = `StatDate/StartTime` for the corresponding heating zone / hot water circuit, or set both `EndDate` and `StatDate` to the same date in the past compared to the regulator current date, like it's done through myVaillant app:
- during disabling "away" mode in the app both start/end dates are set to  `01.01.2015`

it is also recommended to set both `StartTime` and `End time`  to `00:00:00`

### Important note
it is not recommended  to set  `EndDate/EndTime` **earlier than**  `StatDate/StartTime` as it could lead to the unpredictable behavior of the regulator.


### How to check current status of the away mode for specified heating zone /hot water circuit.
There are two approaches:
- read zone/hot water circuit  `EndDate/EndTime` and `StatDate/StartTime` and also  regulator current date and time, and if regulator date and time are inside `StatDate/StartTime`...`EndDate/EndTime` range that means that "away" mode is active.
- read corresponding` z*Status` register: for heating zones, when zone is in "away" mode this register numeric value should be `7`. For HWC circuit it's status could be read from the `HwcStatus` register. It's numeric value for the "away" mode should be the same: `7`. 