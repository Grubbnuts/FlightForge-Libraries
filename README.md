# FlightForge Community Libraries

Shared pull-only component records for FlightForge.

## Structure

- `batteries/` contains reusable battery pack records.
- `motors/vtol/` contains VTOL lift or tilt motor/prop reports.
- `motors/cruise/` contains dedicated cruise motor/prop reports.

Records are JSON objects compatible with FlightForge's local component library format.
FlightForge syncs this repository into the app as read-only community records.
