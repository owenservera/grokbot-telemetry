# sandbox_telemetry_parse — 2026-12-09 23:29:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3436000 lines=7608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7592 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7592} |
| `chromeGpuPssKb` | {'int': 7592} |
| `chromeOtherPssKb` | {'int': 7592} |
| `chromeProcesses` | {'int': 7592} |
| `chromeProfiles` | {'int': 7592} |
| `chromeRendererMaxPssKb` | {'int': 7592} |
| `chromeRendererPssKb` | {'int': 7592} |
| `chromeRenderers` | {'int': 7592} |
| `chromeTabs` | {'int': 7592} |
| `chromeTabsProbedProfiles` | {'int': 7592} |
| `chromeUtilityPssKb` | {'int': 7592} |
| `desktopPssKb` | {'int': 7592} |
| `hostPssKb` | {'int': 7592} |
| `kind` | {'str': 7592} |
| `memAvailableKb` | {'int': 7592} |
| `memTotalKb` | {'int': 7592} |
| `otherPssKb` | {'int': 7592} |
| `processes` | {'int': 7592} |
| `pssFallbackProcesses` | {'int': 7592} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
