# sandbox_telemetry_parse — 2026-12-09 09:26:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3160664 lines=6998
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6984 |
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
| `chromeBrowserPssKb` | {'int': 6984} |
| `chromeGpuPssKb` | {'int': 6984} |
| `chromeOtherPssKb` | {'int': 6984} |
| `chromeProcesses` | {'int': 6984} |
| `chromeProfiles` | {'int': 6984} |
| `chromeRendererMaxPssKb` | {'int': 6984} |
| `chromeRendererPssKb` | {'int': 6984} |
| `chromeRenderers` | {'int': 6984} |
| `chromeTabs` | {'int': 6984} |
| `chromeTabsProbedProfiles` | {'int': 6984} |
| `chromeUtilityPssKb` | {'int': 6984} |
| `desktopPssKb` | {'int': 6984} |
| `hostPssKb` | {'int': 6984} |
| `kind` | {'str': 6984} |
| `memAvailableKb` | {'int': 6984} |
| `memTotalKb` | {'int': 6984} |
| `otherPssKb` | {'int': 6984} |
| `processes` | {'int': 6984} |
| `pssFallbackProcesses` | {'int': 6984} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
