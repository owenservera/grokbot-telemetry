# sandbox_telemetry_parse — 2026-11-30 15:22:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1913730 lines=4236
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4228 |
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
| `chromeBrowserPssKb` | {'int': 4228} |
| `chromeGpuPssKb` | {'int': 4228} |
| `chromeOtherPssKb` | {'int': 4228} |
| `chromeProcesses` | {'int': 4228} |
| `chromeProfiles` | {'int': 4228} |
| `chromeRendererMaxPssKb` | {'int': 4228} |
| `chromeRendererPssKb` | {'int': 4228} |
| `chromeRenderers` | {'int': 4228} |
| `chromeTabs` | {'int': 4228} |
| `chromeTabsProbedProfiles` | {'int': 4228} |
| `chromeUtilityPssKb` | {'int': 4228} |
| `desktopPssKb` | {'int': 4228} |
| `hostPssKb` | {'int': 4228} |
| `kind` | {'str': 4228} |
| `memAvailableKb` | {'int': 4228} |
| `memTotalKb` | {'int': 4228} |
| `otherPssKb` | {'int': 4228} |
| `processes` | {'int': 4228} |
| `pssFallbackProcesses` | {'int': 4228} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
