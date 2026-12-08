# sandbox_telemetry_parse — 2026-12-08 08:42:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2673800 lines=5920
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5908 |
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
| `chromeBrowserPssKb` | {'int': 5908} |
| `chromeGpuPssKb` | {'int': 5908} |
| `chromeOtherPssKb` | {'int': 5908} |
| `chromeProcesses` | {'int': 5908} |
| `chromeProfiles` | {'int': 5908} |
| `chromeRendererMaxPssKb` | {'int': 5908} |
| `chromeRendererPssKb` | {'int': 5908} |
| `chromeRenderers` | {'int': 5908} |
| `chromeTabs` | {'int': 5908} |
| `chromeTabsProbedProfiles` | {'int': 5908} |
| `chromeUtilityPssKb` | {'int': 5908} |
| `desktopPssKb` | {'int': 5908} |
| `hostPssKb` | {'int': 5908} |
| `kind` | {'str': 5908} |
| `memAvailableKb` | {'int': 5908} |
| `memTotalKb` | {'int': 5908} |
| `otherPssKb` | {'int': 5908} |
| `processes` | {'int': 5908} |
| `pssFallbackProcesses` | {'int': 5908} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
