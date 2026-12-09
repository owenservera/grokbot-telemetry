# sandbox_telemetry_parse — 2026-12-09 04:54:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3070677 lines=6799
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6785 |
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
| `chromeBrowserPssKb` | {'int': 6785} |
| `chromeGpuPssKb` | {'int': 6785} |
| `chromeOtherPssKb` | {'int': 6785} |
| `chromeProcesses` | {'int': 6785} |
| `chromeProfiles` | {'int': 6785} |
| `chromeRendererMaxPssKb` | {'int': 6785} |
| `chromeRendererPssKb` | {'int': 6785} |
| `chromeRenderers` | {'int': 6785} |
| `chromeTabs` | {'int': 6785} |
| `chromeTabsProbedProfiles` | {'int': 6785} |
| `chromeUtilityPssKb` | {'int': 6785} |
| `desktopPssKb` | {'int': 6785} |
| `hostPssKb` | {'int': 6785} |
| `kind` | {'str': 6785} |
| `memAvailableKb` | {'int': 6785} |
| `memTotalKb` | {'int': 6785} |
| `otherPssKb` | {'int': 6785} |
| `processes` | {'int': 6785} |
| `pssFallbackProcesses` | {'int': 6785} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
