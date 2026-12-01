# sandbox_telemetry_parse — 2026-12-01 01:25:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2107740 lines=4665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4657 |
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
| `chromeBrowserPssKb` | {'int': 4657} |
| `chromeGpuPssKb` | {'int': 4657} |
| `chromeOtherPssKb` | {'int': 4657} |
| `chromeProcesses` | {'int': 4657} |
| `chromeProfiles` | {'int': 4657} |
| `chromeRendererMaxPssKb` | {'int': 4657} |
| `chromeRendererPssKb` | {'int': 4657} |
| `chromeRenderers` | {'int': 4657} |
| `chromeTabs` | {'int': 4657} |
| `chromeTabsProbedProfiles` | {'int': 4657} |
| `chromeUtilityPssKb` | {'int': 4657} |
| `desktopPssKb` | {'int': 4657} |
| `hostPssKb` | {'int': 4657} |
| `kind` | {'str': 4657} |
| `memAvailableKb` | {'int': 4657} |
| `memTotalKb` | {'int': 4657} |
| `otherPssKb` | {'int': 4657} |
| `processes` | {'int': 4657} |
| `pssFallbackProcesses` | {'int': 4657} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
