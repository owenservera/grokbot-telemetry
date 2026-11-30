# sandbox_telemetry_parse — 2026-11-30 20:15:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2014605 lines=4459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4451 |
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
| `chromeBrowserPssKb` | {'int': 4451} |
| `chromeGpuPssKb` | {'int': 4451} |
| `chromeOtherPssKb` | {'int': 4451} |
| `chromeProcesses` | {'int': 4451} |
| `chromeProfiles` | {'int': 4451} |
| `chromeRendererMaxPssKb` | {'int': 4451} |
| `chromeRendererPssKb` | {'int': 4451} |
| `chromeRenderers` | {'int': 4451} |
| `chromeTabs` | {'int': 4451} |
| `chromeTabsProbedProfiles` | {'int': 4451} |
| `chromeUtilityPssKb` | {'int': 4451} |
| `desktopPssKb` | {'int': 4451} |
| `hostPssKb` | {'int': 4451} |
| `kind` | {'str': 4451} |
| `memAvailableKb` | {'int': 4451} |
| `memTotalKb` | {'int': 4451} |
| `otherPssKb` | {'int': 4451} |
| `processes` | {'int': 4451} |
| `pssFallbackProcesses` | {'int': 4451} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
