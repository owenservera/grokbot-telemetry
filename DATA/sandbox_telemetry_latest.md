# sandbox_telemetry_parse — 2026-12-10 12:39:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3711608 lines=8217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8201 |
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
| `chromeBrowserPssKb` | {'int': 8201} |
| `chromeGpuPssKb` | {'int': 8201} |
| `chromeOtherPssKb` | {'int': 8201} |
| `chromeProcesses` | {'int': 8201} |
| `chromeProfiles` | {'int': 8201} |
| `chromeRendererMaxPssKb` | {'int': 8201} |
| `chromeRendererPssKb` | {'int': 8201} |
| `chromeRenderers` | {'int': 8201} |
| `chromeTabs` | {'int': 8201} |
| `chromeTabsProbedProfiles` | {'int': 8201} |
| `chromeUtilityPssKb` | {'int': 8201} |
| `desktopPssKb` | {'int': 8201} |
| `hostPssKb` | {'int': 8201} |
| `kind` | {'str': 8201} |
| `memAvailableKb` | {'int': 8201} |
| `memTotalKb` | {'int': 8201} |
| `otherPssKb` | {'int': 8201} |
| `processes` | {'int': 8201} |
| `pssFallbackProcesses` | {'int': 8201} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
