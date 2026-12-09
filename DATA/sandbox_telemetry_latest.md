# sandbox_telemetry_parse — 2026-12-09 12:23:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3218559 lines=7126
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7112 |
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
| `chromeBrowserPssKb` | {'int': 7112} |
| `chromeGpuPssKb` | {'int': 7112} |
| `chromeOtherPssKb` | {'int': 7112} |
| `chromeProcesses` | {'int': 7112} |
| `chromeProfiles` | {'int': 7112} |
| `chromeRendererMaxPssKb` | {'int': 7112} |
| `chromeRendererPssKb` | {'int': 7112} |
| `chromeRenderers` | {'int': 7112} |
| `chromeTabs` | {'int': 7112} |
| `chromeTabsProbedProfiles` | {'int': 7112} |
| `chromeUtilityPssKb` | {'int': 7112} |
| `desktopPssKb` | {'int': 7112} |
| `hostPssKb` | {'int': 7112} |
| `kind` | {'str': 7112} |
| `memAvailableKb` | {'int': 7112} |
| `memTotalKb` | {'int': 7112} |
| `otherPssKb` | {'int': 7112} |
| `processes` | {'int': 7112} |
| `pssFallbackProcesses` | {'int': 7112} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
