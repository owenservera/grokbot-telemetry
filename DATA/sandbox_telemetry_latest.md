# sandbox_telemetry_parse — 2026-12-09 11:39:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3203178 lines=7092
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7078 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7078} |
| `chromeGpuPssKb` | {'int': 7078} |
| `chromeOtherPssKb` | {'int': 7078} |
| `chromeProcesses` | {'int': 7078} |
| `chromeProfiles` | {'int': 7078} |
| `chromeRendererMaxPssKb` | {'int': 7078} |
| `chromeRendererPssKb` | {'int': 7078} |
| `chromeRenderers` | {'int': 7078} |
| `chromeTabs` | {'int': 7078} |
| `chromeTabsProbedProfiles` | {'int': 7078} |
| `chromeUtilityPssKb` | {'int': 7078} |
| `desktopPssKb` | {'int': 7078} |
| `hostPssKb` | {'int': 7078} |
| `kind` | {'str': 7078} |
| `memAvailableKb` | {'int': 7078} |
| `memTotalKb` | {'int': 7078} |
| `otherPssKb` | {'int': 7078} |
| `processes` | {'int': 7078} |
| `pssFallbackProcesses` | {'int': 7078} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
