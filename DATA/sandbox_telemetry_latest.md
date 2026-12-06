# sandbox_telemetry_parse — 2026-12-06 15:20:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1820380 lines=4035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4023 |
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
| `chromeBrowserPssKb` | {'int': 4023} |
| `chromeGpuPssKb` | {'int': 4023} |
| `chromeOtherPssKb` | {'int': 4023} |
| `chromeProcesses` | {'int': 4023} |
| `chromeProfiles` | {'int': 4023} |
| `chromeRendererMaxPssKb` | {'int': 4023} |
| `chromeRendererPssKb` | {'int': 4023} |
| `chromeRenderers` | {'int': 4023} |
| `chromeTabs` | {'int': 4023} |
| `chromeTabsProbedProfiles` | {'int': 4023} |
| `chromeUtilityPssKb` | {'int': 4023} |
| `desktopPssKb` | {'int': 4023} |
| `hostPssKb` | {'int': 4023} |
| `kind` | {'str': 4023} |
| `memAvailableKb` | {'int': 4023} |
| `memTotalKb` | {'int': 4023} |
| `otherPssKb` | {'int': 4023} |
| `processes` | {'int': 4023} |
| `pssFallbackProcesses` | {'int': 4023} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
