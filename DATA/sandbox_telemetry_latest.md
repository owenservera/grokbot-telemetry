# sandbox_telemetry_parse — 2026-12-08 20:36:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2906507 lines=6436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6422 |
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
| `chromeBrowserPssKb` | {'int': 6422} |
| `chromeGpuPssKb` | {'int': 6422} |
| `chromeOtherPssKb` | {'int': 6422} |
| `chromeProcesses` | {'int': 6422} |
| `chromeProfiles` | {'int': 6422} |
| `chromeRendererMaxPssKb` | {'int': 6422} |
| `chromeRendererPssKb` | {'int': 6422} |
| `chromeRenderers` | {'int': 6422} |
| `chromeTabs` | {'int': 6422} |
| `chromeTabsProbedProfiles` | {'int': 6422} |
| `chromeUtilityPssKb` | {'int': 6422} |
| `desktopPssKb` | {'int': 6422} |
| `hostPssKb` | {'int': 6422} |
| `kind` | {'str': 6422} |
| `memAvailableKb` | {'int': 6422} |
| `memTotalKb` | {'int': 6422} |
| `otherPssKb` | {'int': 6422} |
| `processes` | {'int': 6422} |
| `pssFallbackProcesses` | {'int': 6422} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
