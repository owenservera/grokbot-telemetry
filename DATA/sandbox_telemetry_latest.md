# sandbox_telemetry_parse — 2026-12-05 01:49:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1136130 lines=2522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2510 |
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
| `chromeBrowserPssKb` | {'int': 2510} |
| `chromeGpuPssKb` | {'int': 2510} |
| `chromeOtherPssKb` | {'int': 2510} |
| `chromeProcesses` | {'int': 2510} |
| `chromeProfiles` | {'int': 2510} |
| `chromeRendererMaxPssKb` | {'int': 2510} |
| `chromeRendererPssKb` | {'int': 2510} |
| `chromeRenderers` | {'int': 2510} |
| `chromeTabs` | {'int': 2510} |
| `chromeTabsProbedProfiles` | {'int': 2510} |
| `chromeUtilityPssKb` | {'int': 2510} |
| `desktopPssKb` | {'int': 2510} |
| `hostPssKb` | {'int': 2510} |
| `kind` | {'str': 2510} |
| `memAvailableKb` | {'int': 2510} |
| `memTotalKb` | {'int': 2510} |
| `otherPssKb` | {'int': 2510} |
| `processes` | {'int': 2510} |
| `pssFallbackProcesses` | {'int': 2510} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
