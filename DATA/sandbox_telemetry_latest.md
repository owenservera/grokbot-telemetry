# sandbox_telemetry_parse — 2026-12-09 14:58:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3270112 lines=7240
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7226 |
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
| `chromeBrowserPssKb` | {'int': 7226} |
| `chromeGpuPssKb` | {'int': 7226} |
| `chromeOtherPssKb` | {'int': 7226} |
| `chromeProcesses` | {'int': 7226} |
| `chromeProfiles` | {'int': 7226} |
| `chromeRendererMaxPssKb` | {'int': 7226} |
| `chromeRendererPssKb` | {'int': 7226} |
| `chromeRenderers` | {'int': 7226} |
| `chromeTabs` | {'int': 7226} |
| `chromeTabsProbedProfiles` | {'int': 7226} |
| `chromeUtilityPssKb` | {'int': 7226} |
| `desktopPssKb` | {'int': 7226} |
| `hostPssKb` | {'int': 7226} |
| `kind` | {'str': 7226} |
| `memAvailableKb` | {'int': 7226} |
| `memTotalKb` | {'int': 7226} |
| `otherPssKb` | {'int': 7226} |
| `processes` | {'int': 7226} |
| `pssFallbackProcesses` | {'int': 7226} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
