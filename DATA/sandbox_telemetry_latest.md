# sandbox_telemetry_parse — 2026-12-07 06:15:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2115944 lines=4688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4676 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4676} |
| `chromeGpuPssKb` | {'int': 4676} |
| `chromeOtherPssKb` | {'int': 4676} |
| `chromeProcesses` | {'int': 4676} |
| `chromeProfiles` | {'int': 4676} |
| `chromeRendererMaxPssKb` | {'int': 4676} |
| `chromeRendererPssKb` | {'int': 4676} |
| `chromeRenderers` | {'int': 4676} |
| `chromeTabs` | {'int': 4676} |
| `chromeTabsProbedProfiles` | {'int': 4676} |
| `chromeUtilityPssKb` | {'int': 4676} |
| `desktopPssKb` | {'int': 4676} |
| `hostPssKb` | {'int': 4676} |
| `kind` | {'str': 4676} |
| `memAvailableKb` | {'int': 4676} |
| `memTotalKb` | {'int': 4676} |
| `otherPssKb` | {'int': 4676} |
| `processes` | {'int': 4676} |
| `pssFallbackProcesses` | {'int': 4676} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
