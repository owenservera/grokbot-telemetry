# sandbox_telemetry_parse — 2026-11-30 10:51:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1821823 lines=4033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4025 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4025} |
| `chromeGpuPssKb` | {'int': 4025} |
| `chromeOtherPssKb` | {'int': 4025} |
| `chromeProcesses` | {'int': 4025} |
| `chromeProfiles` | {'int': 4025} |
| `chromeRendererMaxPssKb` | {'int': 4025} |
| `chromeRendererPssKb` | {'int': 4025} |
| `chromeRenderers` | {'int': 4025} |
| `chromeTabs` | {'int': 4025} |
| `chromeTabsProbedProfiles` | {'int': 4025} |
| `chromeUtilityPssKb` | {'int': 4025} |
| `desktopPssKb` | {'int': 4025} |
| `hostPssKb` | {'int': 4025} |
| `kind` | {'str': 4025} |
| `memAvailableKb` | {'int': 4025} |
| `memTotalKb` | {'int': 4025} |
| `otherPssKb` | {'int': 4025} |
| `processes` | {'int': 4025} |
| `pssFallbackProcesses` | {'int': 4025} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
