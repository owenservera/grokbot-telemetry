# sandbox_telemetry_parse — 2026-12-01 04:03:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2158401 lines=4777
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4769 |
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
| `chromeBrowserPssKb` | {'int': 4769} |
| `chromeGpuPssKb` | {'int': 4769} |
| `chromeOtherPssKb` | {'int': 4769} |
| `chromeProcesses` | {'int': 4769} |
| `chromeProfiles` | {'int': 4769} |
| `chromeRendererMaxPssKb` | {'int': 4769} |
| `chromeRendererPssKb` | {'int': 4769} |
| `chromeRenderers` | {'int': 4769} |
| `chromeTabs` | {'int': 4769} |
| `chromeTabsProbedProfiles` | {'int': 4769} |
| `chromeUtilityPssKb` | {'int': 4769} |
| `desktopPssKb` | {'int': 4769} |
| `hostPssKb` | {'int': 4769} |
| `kind` | {'str': 4769} |
| `memAvailableKb` | {'int': 4769} |
| `memTotalKb` | {'int': 4769} |
| `otherPssKb` | {'int': 4769} |
| `processes` | {'int': 4769} |
| `pssFallbackProcesses` | {'int': 4769} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
