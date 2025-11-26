# PetLibro Home Assistant Integration
Welcome to the **PetLibro Home Assistant Integration**! This repository provides support for PetLibro devices within Home Assistant, enabling control and monitoring directly from your smart home setup.

[![version][versionbadge]][versionlink] [![release][releasebadge]][releaselink] [![community][communitybadge]][communitylink] [![hainstall][hainstallbadge]][hainstall] [![starsbadge][starsbadge]][stars] [![hacs_badge][hacsbadge]][hacs]

![Logo](https://raw.githubusercontent.com/jjjonesjr33/ha_petlibro/master/docs/media/logo.png)

## Supporting the development
[![sponsor][sponsorbadge]][sponsorlink] [![discord][discordsponsorbadge]][discordsponsorlink] [![discord][discordbadge]][discordlink] [![patreon][patreonbadge]][patreonlink] [![kofibadge][kofibadge]][kofi] [![BuyMeCoffee][buymecoffeebadge]][buymecoffee] [![PayPal][paypalbadge]][paypal]

If you enjoy this integration and want to support its development, please consider backing the [co-developers][developerslink]. On the [discussions board][developerslink], you’ll find their support links along with direct links to their GitHub profiles.

[![Developers][developersbadge]][developerslink] [![JJJonesJr33][JJJonesJr33badge]][JJJonesJr33link] [![C4-Dimitri][C4-Dimitribadge]][C4-Dimitrilink] [![FeliGoblin][FeliGoblinbadge]][FeliGoblinlink]

---

## Overview

This integration communicates with PetLibro's API to manage and monitor your devices such as automatic feeders and smart fountains. With this integration, you can track feeding schedules, monitor device status, and even control settings remotely.

### Key Features
- **Real-time Monitoring**: View real-time status of your PetLibro devices.
- **Automated Feeding**: Manage and automate feeding schedules via Home Assistant.
- **Customizable Settings**: Adjust device settings like light, sound, and feeding plans.

## Supported Devices

The current integration supports the following devices:

### Feeders
* Granary Smart Feeder (PLAF103) | Version 2
* Space Smart Feeder (PLAF107)
* Air Smart Feeder (PLAF108)
* Polar Wet Food Feeder (PLAF109)
* Granary Smart Camera Feeder (PLAF203)
* One RFID Smart Feeder (PLAF301)

### Fountains
* Dockstream Smart Fountain (PLWF105)
* Dockstream RFID Smart Fountain (PLWF305)
* Dockstream 2 Smart Fountain | Plug-In Model (PLWF106) 
* Dockstream 2 Smart Fountain | Cordless Model (PLWF116)

We are continually working to expand support for more devices, and community contributions are always welcome.

## API Information

The integration utilizes the official **PetLibro API**, which is responsible for:
- Device Authentication
- Data retrieval (e.g., feeding quantities, device status)
- Device control (e.g., enabling/disabling feeding plans, adjusting settings)

The API is interacted with asynchronously, ensuring non-blocking behavior in Home Assistant. We utilize the following API calls:
- **POST** requests for device commands (e.g., feeding, scheduling)
- **GET** requests for device status and real-time data updates

### Example API Call

Below is a basic example of how the API is accessed in the integration:

```python
async def make_api_call(session, url, data):
    async with session.post(url, json=data) as response:
        if response.status != 200:
            raise PetLibroAPIError(f"Error: {response.status}")
        return await response.json()
```
The API uses token-based authentication, and the token is refreshed automatically during each session. You can configure the API in `config_flow.py` by providing your PetLibro email and password.

## Contributing

If you wish to contribute to this repository, please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Submit a pull request.

We welcome contributions for:
- Adding support for new PetLibro devices
- Enhancing the API integration
- Improving documentation and features

## Installation

For detailed installation instructions, please refer to the [README](https://github.com/jjjonesjr33/petlibro/blob/main/README.md) file in the repository.

## Troubleshooting

If you encounter any issues with the integration, please check the logs in Home Assistant for detailed error messages. Common issues include:
- API token expiration (can be resolved by restarting the integration)
- Unsupported devices (we are working on adding more devices)

Feel free to open an issue on GitHub if you need further assistance!

[stars]: https://github.com/jjjonesjr33/petlibro/stargazers
[starsbadge]: https://img.shields.io/github/stars/jjjonesjr33/petlibro?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyByb2xlPSJpbWciIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgdmlld0JveD0iMCAwIDE2IDE2Ij48cGF0aCBzdHlsZT0iZmlsbDojY2NjY2NjIiBkPSJNOCAuMjVhLjc1Ljc1IDAgMCAxIC42NzMuNDE4bDEuODgyIDMuODE1IDQuMjEuNjEyYS43NS43NSAwIDAgMSAuNDE2IDEuMjc5bC0zLjA0NiAyLjk3LjcxOSA0LjE5MmEuNzUxLjc1MSAwIDAgMS0xLjA4OC43OTFMOCAxMi4zNDdsLTMuNzY2IDEuOThhLjc1Ljc1IDAgMCAxLTEuMDg4LS43OWwuNzItNC4xOTRMLjgxOCA2LjM3NGEuNzUuNzUgMCAwIDEgLjQxNi0xLjI4bDQuMjEtLjYxMUw3LjMyNy42NjhBLjc1Ljc1IDAgMCAxIDggLjI1Wm0wIDIuNDQ1TDYuNjE1IDUuNWEuNzUuNzUgMCAwIDEtLjU2NC40MWwtMy4wOTcuNDUgMi4yNCAyLjE4NGEuNzUuNzUgMCAwIDEgLjIxNi42NjRsLS41MjggMy4wODQgMi43NjktMS40NTZhLjc1Ljc1IDAgMCAxIC42OTggMGwyLjc3IDEuNDU2LS41My0zLjA4NGEuNzUuNzUgMCAwIDEgLjIxNi0uNjY0bDIuMjQtMi4xODMtMy4wOTYtLjQ1YS43NS43NSAwIDAgMS0uNTY0LS40MUw4IDIuNjk0WiI+PC9wYXRoPjwvc3ZnPg==&label=Stars&color=ffffff

[hacs]: https://hacs.xyz
[hacsbadge]: https://img.shields.io/badge/HACS-Custom-black.svg?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=ccc

[hainstall]: https://my.home-assistant.io/redirect/config_flow_start/?domain=petlibro
[hainstallbadge]: https://img.shields.io/badge/dynamic/json?style=for-the-badge&logo=home-assistant&logoColor=ccc&label=usage&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.petlibro.total

[versionlink]: https://github.com/jjjonesjr33/petlibro/releases
[versionbadge]: https://img.shields.io/github/manifest-json/v/jjjonesjr33/petlibro?filename=custom_components%2Fpetlibro%2Fmanifest.json&color=slateblue&style=for-the-badge

[releaselink]: https://github.com/jjjonesjr33/petlibro/releases
[releasebadge]: https://img.shields.io/github/v/release/jjjonesjr33/petlibro?style=for-the-badge&logo=github&logoColor=ccc

[communitylink]: https://community.home-assistant.io/t/petlibro-cloud-integration-non-tuya-wip/759978
[communitybadge]: https://img.shields.io/static/v1.svg?label=Community&message=Forum&color=41bdf5&logo=HomeAssistant&logoColor=white&style=for-the-badge

[developerslink]: https://github.com/jjjonesjr33/petlibro/discussions/56
[developersbadge]: https://img.shields.io/badge/Support%20a%20Developer-❤️-black?style=for-the-badge

[sponsorlink]: https://github.com/sponsors/jjjonesjr33
[sponsorbadge]: https://img.shields.io/badge/Become%20a%20Sponsor-GitHub-black?style=for-the-badge&logo=github&logoColor=white

[sponsorslink]: https://github.com/sponsors/jjjonesjr33
[sponsorsbadge]: https://img.shields.io/github/sponsors/jjjonesjr33?label=Sponsors&style=for-the-badge&logo=github&logoColor=ccc

[patreonlink]: https://www.patreon.com/c/JamieJonesJr
[patreonbadge]: https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white

[kofi]: https://ko-fi.com/jamiejonesjr
[kofibadge]: https://img.shields.io/badge/Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=ffffff

[buymecoffee]: https://www.buymeacoffee.com/jamiejonesjr
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a-coffee-yellow.svg?style=for-the-badge&logo=buymeacoffee&logoColor=ccc

[paypal]: https://paypal.me/jjjonesjr33
[paypalbadge]: https://img.shields.io/badge/paypal-me-blue.svg?style=for-the-badge&logo=paypal&logoColor=ccc

[discordsponsorlink]: https://discord.com/servers/jones-inc-541574294656909312
[discordsponsorbadge]: https://img.shields.io/badge/Support%20on-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white

[discordlink]: https://discord.com/invite/3hkWMry
[discordbadge]: https://img.shields.io/discord/541574294656909312?style=for-the-badge&logo=discord&logoColor=white&color=5865F2

[socialslink]: https://jjjonesjr33.com
[socialsbadge]: https://img.shields.io/badge/Socials-JJJonesJr33-black?style=for-the-badge&logo=rss&logoColor=white

[JJJonesJr33link]: https://github.com/jjjonesjr33
[JJJonesJr33badge]: https://img.shields.io/badge/JJJonesJr33-GitHub-blue?style=for-the-badge&logo=github&logoColor=white

[C4-Dimitrilink]: https://github.com/C4-Dimitri
[C4-Dimitribadge]: https://img.shields.io/badge/C4%20Dimitri-GitHub-red?style=for-the-badge&logo=github&logoColor=white

[FeliGoblinlink]: https://github.com/FeliGoblin
[FeliGoblinbadge]: https://img.shields.io/badge/FeliGoblin-GitHub-green?style=for-the-badge&logo=github&logoColor=white