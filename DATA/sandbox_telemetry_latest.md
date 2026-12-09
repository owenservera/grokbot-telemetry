# sandbox_telemetry_parse — 2026-12-09 04:09:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3054403 lines=6763
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6749 |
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
| `chromeBrowserPssKb` | {'int': 6749} |
| `chromeGpuPssKb` | {'int': 6749} |
| `chromeOtherPssKb` | {'int': 6749} |
| `chromeProcesses` | {'int': 6749} |
| `chromeProfiles` | {'int': 6749} |
| `chromeRendererMaxPssKb` | {'int': 6749} |
| `chromeRendererPssKb` | {'int': 6749} |
| `chromeRenderers` | {'int': 6749} |
| `chromeTabs` | {'int': 6749} |
| `chromeTabsProbedProfiles` | {'int': 6749} |
| `chromeUtilityPssKb` | {'int': 6749} |
| `desktopPssKb` | {'int': 6749} |
| `hostPssKb` | {'int': 6749} |
| `kind` | {'str': 6749} |
| `memAvailableKb` | {'int': 6749} |
| `memTotalKb` | {'int': 6749} |
| `otherPssKb` | {'int': 6749} |
| `processes` | {'int': 6749} |
| `pssFallbackProcesses` | {'int': 6749} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
