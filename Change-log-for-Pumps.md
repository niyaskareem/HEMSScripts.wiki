### 133ECED
* `First Build`
### 133ECEE
* `Added condition to prevent towing while ignition is filtered`
* `Resolved an issue where If tagged in and the device boots up, tagout timer and pin timer is started for 5s`
### 133ECEF								`
* `Seperated RPM based Ignition logic from Analog Vehicles`
* `Added Ignition filter when Journey periodic is sent to prevent false periodic message`
* `Resolved a minor issue where there might not be a tagout if he tag in while keeping the ACC On without starting the vehicle`
### 133ECF5
* `Resolved a minor issue where boot reason in power up message was mapped wrong in the message format`
### 133ED01
* `Changed Powerloss logic to detect powerloss even if it is a power disconnect`
* `Resolved an issue where Fault codes would not trigger if there are multiple faults and no faults reset`
* `Asset shutdown logic improved`
* `Added timer inactive filter to protect starter motor of the pump while remote starting the pump`
* `Removed Geofences`
### 133ED04
* `Resolved an issue where starvation start would not come in case of ign off while the starvation flag is raised and not confirmed`
* `Added one second timer protection`