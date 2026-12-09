# sandbox_telemetry_parse — 2026-12-09 04:34:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3063896 lines=6784
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6770 |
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
| `chromeBrowserPssKb` | {'int': 6770} |
| `chromeGpuPssKb` | {'int': 6770} |
| `chromeOtherPssKb` | {'int': 6770} |
| `chromeProcesses` | {'int': 6770} |
| `chromeProfiles` | {'int': 6770} |
| `chromeRendererMaxPssKb` | {'int': 6770} |
| `chromeRendererPssKb` | {'int': 6770} |
| `chromeRenderers` | {'int': 6770} |
| `chromeTabs` | {'int': 6770} |
| `chromeTabsProbedProfiles` | {'int': 6770} |
| `chromeUtilityPssKb` | {'int': 6770} |
| `desktopPssKb` | {'int': 6770} |
| `hostPssKb` | {'int': 6770} |
| `kind` | {'str': 6770} |
| `memAvailableKb` | {'int': 6770} |
| `memTotalKb` | {'int': 6770} |
| `otherPssKb` | {'int': 6770} |
| `processes` | {'int': 6770} |
| `pssFallbackProcesses` | {'int': 6770} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
