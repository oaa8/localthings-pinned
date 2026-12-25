# Vendored LocalThings (`0.42.0-oaa8-1`)

Reviewed, version-pinned snapshot of [`mbillow/localthings`](https://github.com/mbillow/localthings) (MIT License; see [`LICENSE`](./LICENSE)).

Hosted in a dedicated HACS/Marketplace repository (`oaa8/localthings-pinned`) so every upstream bump and local patch has its own git history and explicit release tags without colliding with `oaa8/homeassistant_alpha` (`Deako Alpha`).

## Audited Upstream Provenance

| Artifact | Source / Version | Verified Digest / Commit |
|---|---|---|
| `localthings` integration | [`mbillow/localthings` `v0.42.0`](https://github.com/mbillow/localthings/releases/tag/v0.42.0) | Commit `a2fafcdb72c4918569572c9b14d0b17cc4a06ddf`<br>`localthings.zip` SHA-256: `d851f7bff72d6c10fcd0b62ab107ca3b9f9b7310fbbaeac233ed14e1a1cb6ed7` |
| `smartthings-local` transport | [`QuiteYellow/SmartThings-Local` `0.1.27`](https://pypi.org/project/smartthings-local/0.1.27/) | Commit `cd873c592acb168ae6f01b4651bbb9f53f807bc7` (GitHub-verified, PyPI trusted publisher)<br>`smartthings_local-0.1.27-py3-none-any.whl` SHA-256: `a144ad7ac92c4f48b454793cab6eff83332d95a1ae0c55a73d74e018dfff802e` |
| `cbor2` codec | `cbor2==6.3.0` | `cp313-musllinux_1_2_x86_64` SHA-256: `9acae7ac21cca02b67082700adcfad611622bf452de9d5376cbf71e651b2f387`<br>`cp314-musllinux_1_2_x86_64` SHA-256: `184d7526837d6435ed2f7c198df1fa0ce9c1ffcadf78fe7875f6be9321e892de` |

## Local Changes from `v0.42.0`

1. **`manifest.json`:** Pinned exact requirements (`cbor2==6.3.0`, `smartthings-local==0.1.27`) and tagged version `0.42.0-oaa8-1` so HA cannot silently pull unreviewed upstream PyPI releases.
2. **Cherry-picked upstream fix [`6f02f652`](https://github.com/mbillow/localthings/commit/6f02f6525e4e6ae3a26486583817a9649ad23d98) (`coordinator.py`, `transport.py`):** Fixes `#1154` (stay on polling when a DTLS fragment length is negotiated — directly affects our `DA_WM_TP1_21_COMMON` Washer `WF50BG8300AEUS` on firmware `30260716`).

## Verified House Appliances (2026-12-21 LAN DTLS Cert Probe)

- **Range** (`ARTIK051_GB_RG_001`, `192.168.86.41:49155`): PASS (standard self-signed cert auth)
- **Washer** (`WF50BG8300AEUS`, `192.168.86.80:49154`): PASS (standard self-signed cert auth)
- **Dryer** (`DVE45B6300W/A3`, `192.168.86.150:49154`): PASS (standard self-signed cert auth)
- **Dishwasher** (`DA_DW_A51_20_COMMON`, `192.168.86.84:49155`): PASS (standard self-signed cert auth)
- **Family Hub Refrigerator** (`25K_REF_LCD_FHUB10.0`, `192.168.86.219:32919`): EXCLUDED (`alert=unknown_ca`, `sct: 1` Owner PSK required — do not use untrusted PSK extraction tools)

## Deployment to Home Assistant

Add `https://github.com/oaa8/localthings-pinned` as a custom Integration repository in HACS / Home Assistant Marketplace (do **not** also install upstream `mbillow/localthings`), install release `v0.42.0-oaa8-1`, and restart Home Assistant Core and add the 4 verified appliances side-by-side with SmartThings before cutting over Energy Dashboard and laundry/dishwasher automations. Do **not** delete appliances from the SmartThings mobile app (removing them resets their Wi-Fi config).
