# Dispenser Schedule Card

A custom Lovelace card for Home Assistant to **view and manage feeding schedules** for supported pet feeders (such as PetLibro Smart Pet Food Feeders).

🔗 Source repository: https://github.com/cristianchelu/dispenser-schedule-card

---

## Overview

The **Dispenser Schedule Card** provides a simple interface for managing automated feeding schedules directly from the Home Assistant dashboard.

It supports:
- Viewing scheduled feed times
- Adding, editing, and removing schedule entries
- Toggling schedules on/off
- Displaying feed amounts and statuses

The card is designed for use with **Home Assistant Lovelace** and integrates with feeder devices via sensors and services.

---

## Features

- 📅 Schedule visualization (daily / weekly support)
- ✏️ Edit, add, and remove feed entries
- 🔄 Enable/disable individual schedule entries
- ⚖️ Custom units and alternate unit conversion
- 🌍 Multi-language support
- 🐾 Support for multiple feeder types

Recent updates include:
- Weekly schedule support  
- Multi-compartment feeder support  
- Improved UI and compatibility fixes for newer Home Assistant versions  

---

## Installation

### Option 1: HACS (Recommended)

[![Open your Home Assistant instance and open the repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=cristianchelu&repository=dispenser-schedule-card&category=plugin)

Or follow these steps:

1. Open HACS (Home Assistant Community Store)
2. Click on the three dots in the top right corner
3. Click on `Custom repositories`
4. In the Repository field, enter https://github.com/cristianchelu/dispenser-schedule-card/
5. In the Category field, select `Dashboard`
6. Click on `Add`
7. Search for `Dispenser Schedule Card` in the list
8. Install the card

More information and screenshots in the official guide:
https://hacs.xyz/docs/faq/custom_repositories/

### Manually

Download `dispenser-schedule-card.min.js` from the Releases tab of this
repository and place it in under your `www` folder, then add this as resource
type "Javascript Module", by following the official HA guide:
https://developers.home-assistant.io/docs/frontend/custom-ui/registering-resources

## Basic Usage

The Dispenser Schedule Card can be used with PetLibro feeders by setting the device type to `petlibro` and providing your feeder's `device_id`.

> The `device_id` should be your specific dry food feeder's device ID. The easiest way to find it is by opening the device in Home Assistant and checking the device URL.

### Minimum PetLibro Configuration

```yaml
type: custom:dispenser-schedule-card
device:
  type: petlibro
  device_id: 3eec2118e5895c302f33ba8d0e14a80a
```

## Recommended PetLibro Configuration

This example adds support for toggling today's feeding schedule on or off from the card.
```yaml
type: custom:dispenser-schedule-card
device:
  type: petlibro
  device_id: 3eec2118e5895c302f33ba8d0e14a80a
  switch:
    state_entity: binary_sensor.jet_s_feeder_today_s_feeding_schedule
    off_button: button.jet_s_feeder_disable_all_plans_today
    on_button: button.jet_s_feeder_enable_all_plans_today
```

> Replace the `device_id`, `binary_sensor`, and `button` entities with the ones from your own PetLibro feeder.

---

## Screenshots

### Includes the following examples:

- Full schedule view for today
- Toggle support for enabling/disabling today's schedule
- Skipping today's remaining feeds
- Skipping, disabling, deleting, and editing individual entries
- Adding new scheduled feeds

***

### Full Schedule View
<img width="566" height="273" alt="image" src="https://github.com/user-attachments/assets/12da77dc-5335-4f83-b9c1-7bcfeb83cd75" />


### Toggle Schedule On/Off
- This can be configured to control only today's schedule instead of the full schedule.

<img width="564" height="148" alt="image" src="https://github.com/user-attachments/assets/c3d08440-7c83-48f9-b4b5-2003e87b1a3a" />


### Skip Today's Remaining Feeds
Disabling the schedule skips all remaining feeds for today (excluding feeds that have already occurred).

<img width="572" height="271" alt="image" src="https://github.com/user-attachments/assets/06833b9f-575c-460b-b4d0-3a08d40d1dc4" />


### Manage Schedule Entries
Supports skipping, disabling, deleting, and editing individual entries.

<img width="621" height="503" alt="image" src="https://github.com/user-attachments/assets/2755af17-7de9-4ab9-9199-46380e08f34e" />


### Edit Schedule Entry

<img width="550" height="449" alt="image" src="https://github.com/user-attachments/assets/5a9c5681-30f7-4a12-80e1-1a6df3e1ba1b" />


### Schedule Limits
Supports adding feeds to the schedule (maximum of 10 entries, limited by PetLibro).

<img width="545" height="63" alt="image" src="https://github.com/user-attachments/assets/1890769f-499c-4dab-be2b-5e71adbaa1b4" />


### Add Scheduled Feed

<img width="567" height="456" alt="image" src="https://github.com/user-attachments/assets/b5a40c81-b61b-4b28-8107-01e03f3a7918" />

---

## Alternative: Markdown Card (Legacy View)

For users who previously used the custom markdown card created by [@yuejon](https://github.com/yuejon), you can continue using a similar layout with the updated PetLibro schedule format.

This version also supports displaying **disabled feeds**.

<img width="560" height="289" alt="image" src="https://github.com/user-attachments/assets/b15625c5-e424-4b6d-9a75-47c523b1b23e" />
<details>
```yaml
type: markdown
title: Jet's Feeding Schedule
content: >-
  <table width=100% border=0> <tr> <td align=center><b>Meal</b></td><td
  align=center><b>Time</b></td><td align=center><b>Amount</b></td><td
  align=center><b>Recurring</b></td><td align=center><b>Status</b></td></tr> {%
  set schedule = state_attr('binary_sensor.jet_s_feeder_feeding_schedule',
  'schedule') or [] %} {% for plan in schedule %} {% if plan.today == true %} {%
  if plan.enabled == false %} <tr><td align=center><font color=#808080>{{
  plan.label }}</font></td> <td align=center><font color=#808080>{{ plan.time
  }}</font></td> <td align=center><font color=#808080>{{ plan.amount_g
  }}g</font></td> <td align=center><font color=#808080><ha-icon
  icon=mdi:repeat-off></ha-icon></font></td> <td align=center><font
  color=#808080><ha-icon icon=mdi:cancel></ha-icon></font></td></tr> {% else %}
  <tr><td align=center>{{ plan.label }}</td> <td align=center>{{ plan.time
  }}</td> <td align=center>{{ plan.amount_g }}g</td> <td align=center> {% if
  plan.recurring == true %}<font color=#4caf50><ha-icon
  icon=mdi:repeat></ha-icon></font> {% else %}<font color=#fdd835><ha-icon
  icon=mdi:repeat-once></ha-icon></font> {% endif %}</td> <td align=center> {%
  if plan.state == 'dispensed' %}<font color=#4caf50><ha-icon
  icon=mdi:check-circle-outline></ha-icon></font> {% elif plan.state ==
  'to_be_skipped' %}<font color=#f37300><ha-icon
  icon=mdi:debug-step-over></ha-icon></font> {% elif plan.state == 'skipped'
  %}<font color=#f32d00><ha-icon icon=mdi:close-circle-outline></ha-icon></font>
  {% elif plan.state == 'pending' %}<font color=#fdd835><ha-icon
  icon=mdi:dots-horizontal-circle-outline></ha-icon></font> {% elif plan.state
  == 'unknown' %}<font color=#808080><ha-icon
  icon=mdi:help-circle-outline></ha-icon></font> {% else %}<font
  color=#f44336><ha-icon icon=mdi:alert-circle-outline></ha-icon></font> {%
  endif %}</td></tr> {% endif %} {% endif %} {% endfor %} </table>
```
</details>

> Replace `binary_sensor.jet_s_feeder_feeding_schedule` with your own feeder's binary sensor.

## Configuration

### Main Options

| Option | Required | Description |
|------|--------|------------|
| `device` | ✅ | Device configuration |
| `editable` | ❌ | `always`, `toggle`, or `never` |
| `unit_of_measurement` | ❌ | Label for feed amount |
| `alternate_unit` | ❌ | Secondary unit conversion |
| `display` | ❌ | Customize states and UI |

---

### Device Configuration

| Option | Required | Description |
|------|--------|------------|
| `type` | ✅ | `xiaomi-smart-feeder`, `xiaomi-smart-feeder-2`, `petlibro`, or `custom` |
| `entity` | ❌ | Sensor containing schedule data (required for some device types, e.g. Xiaomi) |
| `device_id` | ❌ | Device ID (required for `petlibro` devices) |
| `switch` | ❌ | Switch configuration (entity or buttons depending on device type) |
| `actions` | ❌ | Add/edit/remove/toggle services |

---

## Custom Display

You can override labels, colors, and icons for statuses:

```yaml
display:
  failed:
    color: var(--success-color)
    label: Task failed successfully
  My Custom State:
    color: hotpink
    icon: mdi:scale
```

## Requirements

- Home Assistant with **Lovelace UI**
- Home Assistant version **2026.4.0 or newer**
- A compatible feeder integration (e.g., ESPHome or Xiaomi)

> **Note:** For v0.7.0 and newer, the `device:` configuration block is required.

---

## Credits

Created by [Cristian Chelu](https://github.com/cristianchelu).

PetLibro integration support and contributions by [C4-Dimitri](https://github.com/C4-Dimitri).

Original markdown card concept by [yuejon](https://github.com/yuejon).