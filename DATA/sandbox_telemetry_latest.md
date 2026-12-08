# sandbox_telemetry_parse — 2026-12-08 17:15:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2845878 lines=6302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6288 |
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
| `chromeBrowserPssKb` | {'int': 6288} |
| `chromeGpuPssKb` | {'int': 6288} |
| `chromeOtherPssKb` | {'int': 6288} |
| `chromeProcesses` | {'int': 6288} |
| `chromeProfiles` | {'int': 6288} |
| `chromeRendererMaxPssKb` | {'int': 6288} |
| `chromeRendererPssKb` | {'int': 6288} |
| `chromeRenderers` | {'int': 6288} |
| `chromeTabs` | {'int': 6288} |
| `chromeTabsProbedProfiles` | {'int': 6288} |
| `chromeUtilityPssKb` | {'int': 6288} |
| `desktopPssKb` | {'int': 6288} |
| `hostPssKb` | {'int': 6288} |
| `kind` | {'str': 6288} |
| `memAvailableKb` | {'int': 6288} |
| `memTotalKb` | {'int': 6288} |
| `otherPssKb` | {'int': 6288} |
| `processes` | {'int': 6288} |
| `pssFallbackProcesses` | {'int': 6288} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
