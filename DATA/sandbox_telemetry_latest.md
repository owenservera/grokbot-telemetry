# sandbox_telemetry_parse — 2026-12-09 00:30:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2984325 lines=6608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6594 |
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
| `chromeBrowserPssKb` | {'int': 6594} |
| `chromeGpuPssKb` | {'int': 6594} |
| `chromeOtherPssKb` | {'int': 6594} |
| `chromeProcesses` | {'int': 6594} |
| `chromeProfiles` | {'int': 6594} |
| `chromeRendererMaxPssKb` | {'int': 6594} |
| `chromeRendererPssKb` | {'int': 6594} |
| `chromeRenderers` | {'int': 6594} |
| `chromeTabs` | {'int': 6594} |
| `chromeTabsProbedProfiles` | {'int': 6594} |
| `chromeUtilityPssKb` | {'int': 6594} |
| `desktopPssKb` | {'int': 6594} |
| `hostPssKb` | {'int': 6594} |
| `kind` | {'str': 6594} |
| `memAvailableKb` | {'int': 6594} |
| `memTotalKb` | {'int': 6594} |
| `otherPssKb` | {'int': 6594} |
| `processes` | {'int': 6594} |
| `pssFallbackProcesses` | {'int': 6594} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
