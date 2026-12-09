# sandbox_telemetry_parse — 2026-12-09 05:00:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3073392 lines=6805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6791 |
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
| `chromeBrowserPssKb` | {'int': 6791} |
| `chromeGpuPssKb` | {'int': 6791} |
| `chromeOtherPssKb` | {'int': 6791} |
| `chromeProcesses` | {'int': 6791} |
| `chromeProfiles` | {'int': 6791} |
| `chromeRendererMaxPssKb` | {'int': 6791} |
| `chromeRendererPssKb` | {'int': 6791} |
| `chromeRenderers` | {'int': 6791} |
| `chromeTabs` | {'int': 6791} |
| `chromeTabsProbedProfiles` | {'int': 6791} |
| `chromeUtilityPssKb` | {'int': 6791} |
| `desktopPssKb` | {'int': 6791} |
| `hostPssKb` | {'int': 6791} |
| `kind` | {'str': 6791} |
| `memAvailableKb` | {'int': 6791} |
| `memTotalKb` | {'int': 6791} |
| `otherPssKb` | {'int': 6791} |
| `processes` | {'int': 6791} |
| `pssFallbackProcesses` | {'int': 6791} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
