# sandbox_telemetry_parse — 2026-12-10 19:55:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3859401 lines=8545
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8527 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8527} |
| `chromeGpuPssKb` | {'int': 8527} |
| `chromeOtherPssKb` | {'int': 8527} |
| `chromeProcesses` | {'int': 8527} |
| `chromeProfiles` | {'int': 8527} |
| `chromeRendererMaxPssKb` | {'int': 8527} |
| `chromeRendererPssKb` | {'int': 8527} |
| `chromeRenderers` | {'int': 8527} |
| `chromeTabs` | {'int': 8527} |
| `chromeTabsProbedProfiles` | {'int': 8527} |
| `chromeUtilityPssKb` | {'int': 8527} |
| `desktopPssKb` | {'int': 8527} |
| `hostPssKb` | {'int': 8527} |
| `kind` | {'str': 8527} |
| `memAvailableKb` | {'int': 8527} |
| `memTotalKb` | {'int': 8527} |
| `otherPssKb` | {'int': 8527} |
| `processes` | {'int': 8527} |
| `pssFallbackProcesses` | {'int': 8527} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
