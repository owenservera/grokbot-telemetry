# sandbox_telemetry_parse — 2026-12-09 06:04:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3094199 lines=6851
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6837 |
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
| `chromeBrowserPssKb` | {'int': 6837} |
| `chromeGpuPssKb` | {'int': 6837} |
| `chromeOtherPssKb` | {'int': 6837} |
| `chromeProcesses` | {'int': 6837} |
| `chromeProfiles` | {'int': 6837} |
| `chromeRendererMaxPssKb` | {'int': 6837} |
| `chromeRendererPssKb` | {'int': 6837} |
| `chromeRenderers` | {'int': 6837} |
| `chromeTabs` | {'int': 6837} |
| `chromeTabsProbedProfiles` | {'int': 6837} |
| `chromeUtilityPssKb` | {'int': 6837} |
| `desktopPssKb` | {'int': 6837} |
| `hostPssKb` | {'int': 6837} |
| `kind` | {'str': 6837} |
| `memAvailableKb` | {'int': 6837} |
| `memTotalKb` | {'int': 6837} |
| `otherPssKb` | {'int': 6837} |
| `processes` | {'int': 6837} |
| `pssFallbackProcesses` | {'int': 6837} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
