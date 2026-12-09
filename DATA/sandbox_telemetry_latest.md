# sandbox_telemetry_parse — 2026-12-09 09:54:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3168804 lines=7016
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7002 |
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
| `chromeBrowserPssKb` | {'int': 7002} |
| `chromeGpuPssKb` | {'int': 7002} |
| `chromeOtherPssKb` | {'int': 7002} |
| `chromeProcesses` | {'int': 7002} |
| `chromeProfiles` | {'int': 7002} |
| `chromeRendererMaxPssKb` | {'int': 7002} |
| `chromeRendererPssKb` | {'int': 7002} |
| `chromeRenderers` | {'int': 7002} |
| `chromeTabs` | {'int': 7002} |
| `chromeTabsProbedProfiles` | {'int': 7002} |
| `chromeUtilityPssKb` | {'int': 7002} |
| `desktopPssKb` | {'int': 7002} |
| `hostPssKb` | {'int': 7002} |
| `kind` | {'str': 7002} |
| `memAvailableKb` | {'int': 7002} |
| `memTotalKb` | {'int': 7002} |
| `otherPssKb` | {'int': 7002} |
| `processes` | {'int': 7002} |
| `pssFallbackProcesses` | {'int': 7002} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
