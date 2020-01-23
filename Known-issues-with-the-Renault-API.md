This list details some of the known issues and inconsistencies identified with Renault's API. These are _not_ bugs with Pyze, so please don't raise issues about them (unless they're causing problems in Pyze and we need to introduce a workaround).

# General issues

## Status does not update, car does not respond to commands
- The Zoe will not update its status in "deep sleep" - about ten minutes after you lock the car, unless it's charging. It will periodically wake from this state when plugged in, or if it receives some commands (such as "start preconditioning").
- The telematic control unit (TCU) in the Zoe can be flaky and sometimes needs a reset before it will talk to Renault's servers.
## Some endpoints return 403 (`Access is denied for this resource`)
- You need the correct sort of ZE subscription to be able to access some endpoints. For reasons unlikely to become clear, Renault split access to the API into two packages, in the UK called "MY ZE Connect with navigation" and the improbably-spelled "MY ZE Inter@ctive". One's supposedly for read-only access, and one is supposed to also allow preconditioning and charge scheduling. You get both when you buy the car(!). Make sure both are active on your account.
- It takes a long time for Renault's systems to update to reflect account changes. If you've recently signed up or renewed a subscription, try again tomorrow.

# Battery status

## Available data is inconsistent or incorrect
 - `batteryTemperature` is not always present.
 - `chargingStatus` gives inconsistent values between ZE40 and ZE50 Zoes.
 - `batteryAvailableEnergy` only returns sane values for ZE50.
 - `batteryCapacity` appears to always return `0`.
 - `timestamp` sometimes only relates to the `chargingInstantaneousPower` field, while other values returned are stale

# Charge history

## Data is not available
  - I have never seen any data returned by this endpoint. Others have. Does not seem to relate to model of car.

# Charge stats
## Data is not available
  - Currently (2020-01-23) this endpoint is broken at Renault's end and returns a 500 Server Error: `java.time.ZonedDateTime cannot be cast to java.time.YearMonth`. This is not a bug with Pyze.
 
# HVAC status
## Data is inaccurate
  - I've never seen `hvacStatus` be anything other than `off`, even when preconditioning is in progress.

# Lock status
## Endpoint is unimplemented
  - This endpoint returns `501: Not Implemented`. It's unclear if an implementation of this endpoint will be made available.

# Location
## Endpoint is unimplemented
  - This endpoint returns `501: Not Implemented`. It's unclear if an implementation of this endpoint will be made available.