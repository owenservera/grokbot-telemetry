# sandbox_telemetry_parse — 2026-12-09 15:34:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3282796 lines=7268
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7254 |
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
| `chromeBrowserPssKb` | {'int': 7254} |
| `chromeGpuPssKb` | {'int': 7254} |
| `chromeOtherPssKb` | {'int': 7254} |
| `chromeProcesses` | {'int': 7254} |
| `chromeProfiles` | {'int': 7254} |
| `chromeRendererMaxPssKb` | {'int': 7254} |
| `chromeRendererPssKb` | {'int': 7254} |
| `chromeRenderers` | {'int': 7254} |
| `chromeTabs` | {'int': 7254} |
| `chromeTabsProbedProfiles` | {'int': 7254} |
| `chromeUtilityPssKb` | {'int': 7254} |
| `desktopPssKb` | {'int': 7254} |
| `hostPssKb` | {'int': 7254} |
| `kind` | {'str': 7254} |
| `memAvailableKb` | {'int': 7254} |
| `memTotalKb` | {'int': 7254} |
| `otherPssKb` | {'int': 7254} |
| `processes` | {'int': 7254} |
| `pssFallbackProcesses` | {'int': 7254} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
