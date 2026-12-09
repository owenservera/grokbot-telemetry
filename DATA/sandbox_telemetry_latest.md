# sandbox_telemetry_parse — 2026-12-09 12:00:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3212676 lines=7113
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7099 |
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
| `chromeBrowserPssKb` | {'int': 7099} |
| `chromeGpuPssKb` | {'int': 7099} |
| `chromeOtherPssKb` | {'int': 7099} |
| `chromeProcesses` | {'int': 7099} |
| `chromeProfiles` | {'int': 7099} |
| `chromeRendererMaxPssKb` | {'int': 7099} |
| `chromeRendererPssKb` | {'int': 7099} |
| `chromeRenderers` | {'int': 7099} |
| `chromeTabs` | {'int': 7099} |
| `chromeTabsProbedProfiles` | {'int': 7099} |
| `chromeUtilityPssKb` | {'int': 7099} |
| `desktopPssKb` | {'int': 7099} |
| `hostPssKb` | {'int': 7099} |
| `kind` | {'str': 7099} |
| `memAvailableKb` | {'int': 7099} |
| `memTotalKb` | {'int': 7099} |
| `otherPssKb` | {'int': 7099} |
| `processes` | {'int': 7099} |
| `pssFallbackProcesses` | {'int': 7099} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
