# sandbox_telemetry_parse — 2026-12-01 13:04:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2326148 lines=5148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5140 |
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
| `chromeBrowserPssKb` | {'int': 5140} |
| `chromeGpuPssKb` | {'int': 5140} |
| `chromeOtherPssKb` | {'int': 5140} |
| `chromeProcesses` | {'int': 5140} |
| `chromeProfiles` | {'int': 5140} |
| `chromeRendererMaxPssKb` | {'int': 5140} |
| `chromeRendererPssKb` | {'int': 5140} |
| `chromeRenderers` | {'int': 5140} |
| `chromeTabs` | {'int': 5140} |
| `chromeTabsProbedProfiles` | {'int': 5140} |
| `chromeUtilityPssKb` | {'int': 5140} |
| `desktopPssKb` | {'int': 5140} |
| `hostPssKb` | {'int': 5140} |
| `kind` | {'str': 5140} |
| `memAvailableKb` | {'int': 5140} |
| `memTotalKb` | {'int': 5140} |
| `otherPssKb` | {'int': 5140} |
| `processes` | {'int': 5140} |
| `pssFallbackProcesses` | {'int': 5140} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
