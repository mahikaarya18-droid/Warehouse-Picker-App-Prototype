# Warehouse Picker App Prototype

A clickable prototype of a handheld scanner app for warehouse pickers. Press the scan trigger to walk a multi-order cart pick from badge sign-in to the Pack drop. Beside the device, a live system log shows what the warehouse system and an AI agent do behind each scan.

All products, orders, POs and locations are sample data made up for this demo.

## Animated product walkthrough

**[Download the full 7:59 animated walkthrough (MP4)](https://github.com/mahikaarya18-droid/Warehouse-Picker-App-Prototype/releases/download/walkthrough-v1/Warehouse-Pick-Workflow.mp4)** · [Release details](https://github.com/mahikaarya18-droid/Warehouse-Picker-App-Prototype/releases/tag/walkthrough-v1)

A companion 7-minute, 59-second 3D animated walkthrough illustrates the end-to-end fulfillment design, from order intake to the Pack handoff. It connects the handheld picker experience to the backend decision logic: inventory allocation, order release, SLA slack-based prioritization, batching, cart assignment and routing. It also demonstrates FIFO and quality-hold validation, runner and lift handoffs, AI-assisted aged-stock discovery, launch-to-peak scaling, and potential goods-to-person automation.

## Try it

Open `index.html` in any modern browser. Click the **Scan** trigger, or press Space, for each scan.

## Scenarios

| Scenario | What it shows |
|---|---|
| Core pick flow | Every scan goes right, from badge sign-in through cart setup, location, item and tote scans, to the Pack drop |
| Mezzanine cart: lift handoff | An upstairs picker parks the full cart in a lift lane, and only the cart rides down |
| Runner: cart to Pack | A runner badge opens runner screens to move a full cart to Pack and send an empty one back up |
| Short pick | An empty bin is reported, the system adds the item from a nearby bin as the next stop, and an AI agent opens a search task |
| Wrong item and wrong PO | Scan validation blocks the wrong colour and a held PO, and accepts a newer PO with a FIFO-miss note |
| Aged stock: blue dot and camera | Colour dots mark stock age, and an optional camera finder highlights the oldest units in the bin |
| Quality hold mid-pick | A hold lands after units are already in a tote, and the picker bags them while a replacement stop is added |

## Design ideas

- **The badge sets the role.** Pickers and runners get different screens from the same device.
- **One cart scan assigns every tote.** Each put is still confirmed with a tote scan.
- **Scan validation at the source.** Wrong items and held stock are blocked at the scan, not at Pack.
- **Unhappy paths are first-class.** Short picks, damage, full totes, oversized items and quality holds each have their own flow.
- **AI with clear limits.** The AI agent opens search tasks and reads bin photos, but never changes inventory on its own.
- **Level-aware route map.** Each picker sees only their own level's route, with the current leg highlighted.

## Built with

A single self-contained HTML file with plain JavaScript and CSS, and no build step. It uses the Figtree font from Google Fonts.
