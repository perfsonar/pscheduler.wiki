This page describes


# `iso8601` - Conversion of ISO 8601 Values

## `duration_as_seconds(value)`

Calculates the number of seconds in an ISO 8601 duration.

### Parameters

`value` - A string containing an ISO 8601 duration (e.g., `P1W3DT9H`).

### Return Value

An integer (e.g., `896400`).

### Example

`import "pscheduler/iso8601" as iso; duration_as_seconds("PT1H2M3S")`  -> `3723`


# `si` - Conversion of numbers in SI units

## `as_integer(value)`

Converts a 

### Parameters

`value` - A string containing an ISO 8601 duration (e.g., `P1W3DT9H`).

### Return Value

An integer (e.g., `896400`).

### Examples

`import "pscheduler/si" as si; si::as_integer("12ki")` -> `12288`

`import "pscheduler/si" as si; si::as_integer("12.34M")` -> `12340000`

`import "pscheduler/si" as si; si::as_integer(8675309)` -> `8675309`