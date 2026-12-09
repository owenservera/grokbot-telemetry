# sandbox_telemetry_parse — 2026-12-09 02:33:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3026823 lines=6702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6688 |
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
| `chromeBrowserPssKb` | {'int': 6688} |
| `chromeGpuPssKb` | {'int': 6688} |
| `chromeOtherPssKb` | {'int': 6688} |
| `chromeProcesses` | {'int': 6688} |
| `chromeProfiles` | {'int': 6688} |
| `chromeRendererMaxPssKb` | {'int': 6688} |
| `chromeRendererPssKb` | {'int': 6688} |
| `chromeRenderers` | {'int': 6688} |
| `chromeTabs` | {'int': 6688} |
| `chromeTabsProbedProfiles` | {'int': 6688} |
| `chromeUtilityPssKb` | {'int': 6688} |
| `desktopPssKb` | {'int': 6688} |
| `hostPssKb` | {'int': 6688} |
| `kind` | {'str': 6688} |
| `memAvailableKb` | {'int': 6688} |
| `memTotalKb` | {'int': 6688} |
| `otherPssKb` | {'int': 6688} |
| `processes` | {'int': 6688} |
| `pssFallbackProcesses` | {'int': 6688} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
