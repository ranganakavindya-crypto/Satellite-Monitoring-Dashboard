# Power BI Satellite Dashboard Layout Guide

## Page Name

Satellite Monitoring Dashboard

## Top Row (KPI Cards)

1.  Satellite Count
2.  Average Altitude (km)
3.  Average Signal Strength (%)
4.  Average Temperature (°C)

## Middle Section

Left: - Line Chart - Axis: Date - Values: Velocity_km_s, Altitude_km

Right: - Map Visual - Latitude - Longitude - Legend: Satellite_Name -
Size: Signal_Strength

## Lower Section

Left: - Column Chart - Axis: Date - Value: Signal_Strength

Right: - Area Chart - Axis: Date - Value: Altitude_km

## Bottom Section

1.  Temperature Column Chart
2.  Temperature Area Trend Chart

## Left Panel Filters (Slicers)

-   Satellite_Name
-   Date
-   Signal_Strength
-   Altitude_km

## Measures (DAX)

Satellite Count = DISTINCTCOUNT(TelemetryData\[Satellite_Name\])
Avg Temperature = AVERAGE(TelemetryData[Temperature_C])

Average Altitude = AVERAGE(TelemetryData\[Altitude_km\])
Average Altitude = AVERAGE(TelemetryData[Altitude_km])

Avg Signal = AVERAGE(TelemetryData\[Signal_Strength\])
Avg Signal = AVERAGE(TelemetryData[Signal_Strength])

Avg Temperature = AVERAGE(TelemetryData\[Temperature_C\])
Avg Temperature = AVERAGE(TelemetryData[Temperature_C])

## Theme

Import the NASA dark theme JSON file into Power BI: View → Themes →
Browse for themes.
