### 133ECED
* `First Build`
### 133ECEE
* `Added condition to prevent towing while ignition is filtered`
* `Resolved an issue where If tagged in and the device boots up, tagout timer and pin timer is started for 5s`
### 133ECEF
* `Seperated RPM based Ignition logic from Analog Vehicles`
* `Added Ignition filter when Journey periodic is sent to prevent false periodic message`	
* `Resolved a minor issue where there might not be a tagout if he tag in while keeping the ACC On without starting the vehicle`
* `Resolved a bug where ignition status counter was wrongly mapped in REPLACE0,REPLACE4 and REPLACE5`
* `Added heading tolerance angle`
### 133ECF5
* `Resolved an issue where Multiple tagin before tagout results in a fake tag in and added tagout timer with every tap of the card`
* `Resolved a minor issue where boot reason in power up message was mapped wrong in the message format`
### 133ECF6
* `Added tagout in case if the asset is in different mode`
### 133ED01
* `Changed Powerloss logic to detect powerloss even if it is a power disconnect`
* `Resolved an issue where Fault codes would not trigger if there are multiple faults and no faults reset`
* `Increased IDLE distance from 20m to 50m`
* `Added GPS validity to Geofence events`
* `Removed Power disconnect`
* `Removed Geofences`
### 133ED04
* `Added one second timer protection`