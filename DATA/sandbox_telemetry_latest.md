# sandbox_telemetry_parse — 2026-12-07 00:30:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2007290 lines=4448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4436 |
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
| `chromeBrowserPssKb` | {'int': 4436} |
| `chromeGpuPssKb` | {'int': 4436} |
| `chromeOtherPssKb` | {'int': 4436} |
| `chromeProcesses` | {'int': 4436} |
| `chromeProfiles` | {'int': 4436} |
| `chromeRendererMaxPssKb` | {'int': 4436} |
| `chromeRendererPssKb` | {'int': 4436} |
| `chromeRenderers` | {'int': 4436} |
| `chromeTabs` | {'int': 4436} |
| `chromeTabsProbedProfiles` | {'int': 4436} |
| `chromeUtilityPssKb` | {'int': 4436} |
| `desktopPssKb` | {'int': 4436} |
| `hostPssKb` | {'int': 4436} |
| `kind` | {'str': 4436} |
| `memAvailableKb` | {'int': 4436} |
| `memTotalKb` | {'int': 4436} |
| `otherPssKb` | {'int': 4436} |
| `processes` | {'int': 4436} |
| `pssFallbackProcesses` | {'int': 4436} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
