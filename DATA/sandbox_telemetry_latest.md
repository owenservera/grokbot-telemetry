# sandbox_telemetry_parse — 2026-12-04 15:12:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=937172 lines=2082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2070 |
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
| `chromeBrowserPssKb` | {'int': 2070} |
| `chromeGpuPssKb` | {'int': 2070} |
| `chromeOtherPssKb` | {'int': 2070} |
| `chromeProcesses` | {'int': 2070} |
| `chromeProfiles` | {'int': 2070} |
| `chromeRendererMaxPssKb` | {'int': 2070} |
| `chromeRendererPssKb` | {'int': 2070} |
| `chromeRenderers` | {'int': 2070} |
| `chromeTabs` | {'int': 2070} |
| `chromeTabsProbedProfiles` | {'int': 2070} |
| `chromeUtilityPssKb` | {'int': 2070} |
| `desktopPssKb` | {'int': 2070} |
| `hostPssKb` | {'int': 2070} |
| `kind` | {'str': 2070} |
| `memAvailableKb` | {'int': 2070} |
| `memTotalKb` | {'int': 2070} |
| `otherPssKb` | {'int': 2070} |
| `processes` | {'int': 2070} |
| `pssFallbackProcesses` | {'int': 2070} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
