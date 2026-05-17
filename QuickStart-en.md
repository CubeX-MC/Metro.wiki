**English** | [中文](QuickStart-zh)

# Quick Start

## Create Your First Line

1. `/m line create line1 "Line 1"`
2. `/m line setcolor line1 &9`
3. `/m line setterminus line1 "East Terminus"`

## Create a Stop

1. `/m stop create station1 "Central Station"`
2. Left/right-click with a golden hoe to mark two corners of the station area
3. `/m stop setcorners station1` — apply the selection
4. Stand on a powered rail inside the stop area and run `/m stop setpoint` — set the boarding point
5. `/m line addstop line1 station1` — add the stop to your line

## Player Usage

Right-click a powered rail inside a Stop to summon and board a minecart. The system handles travel, stops, and arrivals automatically.

## Next Steps

- Configure line pricing: see [Commands](Commands-en) for pricing options
- Set up minecart portals: see [Commands](Commands-en) for portal management
- Enable web map integration: see [Configuration](Config-en)
