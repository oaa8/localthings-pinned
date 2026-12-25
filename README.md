# LocalThings (Pinned)

Audited, version-pinned mirror of [mbillow/localthings](https://github.com/mbillow/localthings) for Home Assistant Marketplace / HACS, with locked Python requirements and explicit release tags (0.42.0-oaa8-1).

See [PROVENANCE.md](./PROVENANCE.md) for verified upstream commits, SHA-256 artifact digests, local patches, and verified LAN appliance probe results.

## Installation (HA Marketplace / HACS)

1. In Home Assistant, open **HACS / Marketplace -> Custom repositories**.
2. Add `https://github.com/oaa8/localthings-pinned` with category **Integration**.
3. Install **LocalThings (Pinned)** (`v0.42.0-oaa8-1`) and restart Home Assistant Core.
4. Add your appliances side-by-side with SmartThings before cutting over automations or Energy Dashboard sensors. Do **not** delete appliances from the SmartThings mobile app (removing them resets their Wi-Fi config).
