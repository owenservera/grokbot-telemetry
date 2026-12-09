# sandbox_telemetry_parse — 2026-12-09 18:59:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3350892 lines=7420
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7404 |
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
| `chromeBrowserPssKb` | {'int': 7404} |
| `chromeGpuPssKb` | {'int': 7404} |
| `chromeOtherPssKb` | {'int': 7404} |
| `chromeProcesses` | {'int': 7404} |
| `chromeProfiles` | {'int': 7404} |
| `chromeRendererMaxPssKb` | {'int': 7404} |
| `chromeRendererPssKb` | {'int': 7404} |
| `chromeRenderers` | {'int': 7404} |
| `chromeTabs` | {'int': 7404} |
| `chromeTabsProbedProfiles` | {'int': 7404} |
| `chromeUtilityPssKb` | {'int': 7404} |
| `desktopPssKb` | {'int': 7404} |
| `hostPssKb` | {'int': 7404} |
| `kind` | {'str': 7404} |
| `memAvailableKb` | {'int': 7404} |
| `memTotalKb` | {'int': 7404} |
| `otherPssKb` | {'int': 7404} |
| `processes` | {'int': 7404} |
| `pssFallbackProcesses` | {'int': 7404} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
