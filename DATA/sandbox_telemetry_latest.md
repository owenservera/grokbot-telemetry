# sandbox_telemetry_parse — 2026-12-01 12:26:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2313490 lines=5120
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5112 |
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
| `chromeBrowserPssKb` | {'int': 5112} |
| `chromeGpuPssKb` | {'int': 5112} |
| `chromeOtherPssKb` | {'int': 5112} |
| `chromeProcesses` | {'int': 5112} |
| `chromeProfiles` | {'int': 5112} |
| `chromeRendererMaxPssKb` | {'int': 5112} |
| `chromeRendererPssKb` | {'int': 5112} |
| `chromeRenderers` | {'int': 5112} |
| `chromeTabs` | {'int': 5112} |
| `chromeTabsProbedProfiles` | {'int': 5112} |
| `chromeUtilityPssKb` | {'int': 5112} |
| `desktopPssKb` | {'int': 5112} |
| `hostPssKb` | {'int': 5112} |
| `kind` | {'str': 5112} |
| `memAvailableKb` | {'int': 5112} |
| `memTotalKb` | {'int': 5112} |
| `otherPssKb` | {'int': 5112} |
| `processes` | {'int': 5112} |
| `pssFallbackProcesses` | {'int': 5112} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
