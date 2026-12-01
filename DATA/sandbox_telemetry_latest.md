# sandbox_telemetry_parse — 2026-12-01 12:54:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2322530 lines=5140
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5132 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 5132} |
| `chromeGpuPssKb` | {'int': 5132} |
| `chromeOtherPssKb` | {'int': 5132} |
| `chromeProcesses` | {'int': 5132} |
| `chromeProfiles` | {'int': 5132} |
| `chromeRendererMaxPssKb` | {'int': 5132} |
| `chromeRendererPssKb` | {'int': 5132} |
| `chromeRenderers` | {'int': 5132} |
| `chromeTabs` | {'int': 5132} |
| `chromeTabsProbedProfiles` | {'int': 5132} |
| `chromeUtilityPssKb` | {'int': 5132} |
| `desktopPssKb` | {'int': 5132} |
| `hostPssKb` | {'int': 5132} |
| `kind` | {'str': 5132} |
| `memAvailableKb` | {'int': 5132} |
| `memTotalKb` | {'int': 5132} |
| `otherPssKb` | {'int': 5132} |
| `processes` | {'int': 5132} |
| `pssFallbackProcesses` | {'int': 5132} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
