# sandbox_telemetry_parse — 2026-12-09 04:28:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3060732 lines=6777
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6763 |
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
| `chromeBrowserPssKb` | {'int': 6763} |
| `chromeGpuPssKb` | {'int': 6763} |
| `chromeOtherPssKb` | {'int': 6763} |
| `chromeProcesses` | {'int': 6763} |
| `chromeProfiles` | {'int': 6763} |
| `chromeRendererMaxPssKb` | {'int': 6763} |
| `chromeRendererPssKb` | {'int': 6763} |
| `chromeRenderers` | {'int': 6763} |
| `chromeTabs` | {'int': 6763} |
| `chromeTabsProbedProfiles` | {'int': 6763} |
| `chromeUtilityPssKb` | {'int': 6763} |
| `desktopPssKb` | {'int': 6763} |
| `hostPssKb` | {'int': 6763} |
| `kind` | {'str': 6763} |
| `memAvailableKb` | {'int': 6763} |
| `memTotalKb` | {'int': 6763} |
| `otherPssKb` | {'int': 6763} |
| `processes` | {'int': 6763} |
| `pssFallbackProcesses` | {'int': 6763} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
