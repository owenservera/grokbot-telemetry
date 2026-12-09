# sandbox_telemetry_parse — 2026-12-09 13:11:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3235283 lines=7163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7149 |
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
| `chromeBrowserPssKb` | {'int': 7149} |
| `chromeGpuPssKb` | {'int': 7149} |
| `chromeOtherPssKb` | {'int': 7149} |
| `chromeProcesses` | {'int': 7149} |
| `chromeProfiles` | {'int': 7149} |
| `chromeRendererMaxPssKb` | {'int': 7149} |
| `chromeRendererPssKb` | {'int': 7149} |
| `chromeRenderers` | {'int': 7149} |
| `chromeTabs` | {'int': 7149} |
| `chromeTabsProbedProfiles` | {'int': 7149} |
| `chromeUtilityPssKb` | {'int': 7149} |
| `desktopPssKb` | {'int': 7149} |
| `hostPssKb` | {'int': 7149} |
| `kind` | {'str': 7149} |
| `memAvailableKb` | {'int': 7149} |
| `memTotalKb` | {'int': 7149} |
| `otherPssKb` | {'int': 7149} |
| `processes` | {'int': 7149} |
| `pssFallbackProcesses` | {'int': 7149} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
