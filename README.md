# Inventory

An iPhone app that answers "where did I put it?". Record what is stored at home, in the attic or in the shed, place it on a floor plan, and keep a care log for the garden.

This repository presents the product. The source code is private.

| Storage | Home plan | Garden | History |
| --- | --- | --- | --- |
| ![Storage zones and item counts](screenshots/inventory.png) | ![Floor plan with rooms](screenshots/home-plan.png) | ![Garden beds and care dates](screenshots/garden.png) | ![History of added and moved items](screenshots/history.png) |

## What it does

- **Storage:** items with quantity, exact place and notes. Search works by description too, for example "blue box".
- **Home plan:** floors, rooms and furniture on a grid, down to the shelf an item is on.
- **Garden:** beds and plants, a watering and feeding log, one-time and repeating reminders.
- **History:** who added, moved or removed an item, and where it was before.
- **Languages:** English, Russian, Spanish, Portuguese, Italian, French and German.

## Product decisions

- **The personal inventory works offline and without an account.** It is stored on the phone.
- **Personal and family notes are separate.** The owner chooses which sections to share.
- **Backups are encrypted.** The app keeps the last seven copies in a folder the user selects.
- **Updates must not lose data.** New versions read earlier data formats.

## Technology

Swift and SwiftUI for iOS 17 and later, with no third-party libraries.

## Status

Version 0.1.1, December 2026. In development and not yet released in the App Store. Tested in the iPhone simulator. Family sharing is still being built and tested. The screenshots use sample data.

## My role

I own the product: idea, requirements, priorities and acceptance.
