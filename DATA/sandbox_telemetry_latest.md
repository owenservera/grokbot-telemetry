# sandbox_telemetry_parse — 2026-12-07 09:08:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2177547 lines=4824
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4812 |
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
| `chromeBrowserPssKb` | {'int': 4812} |
| `chromeGpuPssKb` | {'int': 4812} |
| `chromeOtherPssKb` | {'int': 4812} |
| `chromeProcesses` | {'int': 4812} |
| `chromeProfiles` | {'int': 4812} |
| `chromeRendererMaxPssKb` | {'int': 4812} |
| `chromeRendererPssKb` | {'int': 4812} |
| `chromeRenderers` | {'int': 4812} |
| `chromeTabs` | {'int': 4812} |
| `chromeTabsProbedProfiles` | {'int': 4812} |
| `chromeUtilityPssKb` | {'int': 4812} |
| `desktopPssKb` | {'int': 4812} |
| `hostPssKb` | {'int': 4812} |
| `kind` | {'str': 4812} |
| `memAvailableKb` | {'int': 4812} |
| `memTotalKb` | {'int': 4812} |
| `otherPssKb` | {'int': 4812} |
| `processes` | {'int': 4812} |
| `pssFallbackProcesses` | {'int': 4812} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
