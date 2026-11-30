# sandbox_telemetry_parse — 2026-11-30 13:42:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1878398 lines=4158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4150 |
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
| `chromeBrowserPssKb` | {'int': 4150} |
| `chromeGpuPssKb` | {'int': 4150} |
| `chromeOtherPssKb` | {'int': 4150} |
| `chromeProcesses` | {'int': 4150} |
| `chromeProfiles` | {'int': 4150} |
| `chromeRendererMaxPssKb` | {'int': 4150} |
| `chromeRendererPssKb` | {'int': 4150} |
| `chromeRenderers` | {'int': 4150} |
| `chromeTabs` | {'int': 4150} |
| `chromeTabsProbedProfiles` | {'int': 4150} |
| `chromeUtilityPssKb` | {'int': 4150} |
| `desktopPssKb` | {'int': 4150} |
| `hostPssKb` | {'int': 4150} |
| `kind` | {'str': 4150} |
| `memAvailableKb` | {'int': 4150} |
| `memTotalKb` | {'int': 4150} |
| `otherPssKb` | {'int': 4150} |
| `processes` | {'int': 4150} |
| `pssFallbackProcesses` | {'int': 4150} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
