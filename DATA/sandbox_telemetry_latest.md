# sandbox_telemetry_parse — 2026-12-10 21:16:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3889294 lines=8611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8593 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8593} |
| `chromeGpuPssKb` | {'int': 8593} |
| `chromeOtherPssKb` | {'int': 8593} |
| `chromeProcesses` | {'int': 8593} |
| `chromeProfiles` | {'int': 8593} |
| `chromeRendererMaxPssKb` | {'int': 8593} |
| `chromeRendererPssKb` | {'int': 8593} |
| `chromeRenderers` | {'int': 8593} |
| `chromeTabs` | {'int': 8593} |
| `chromeTabsProbedProfiles` | {'int': 8593} |
| `chromeUtilityPssKb` | {'int': 8593} |
| `desktopPssKb` | {'int': 8593} |
| `hostPssKb` | {'int': 8593} |
| `kind` | {'str': 8593} |
| `memAvailableKb` | {'int': 8593} |
| `memTotalKb` | {'int': 8593} |
| `otherPssKb` | {'int': 8593} |
| `processes` | {'int': 8593} |
| `pssFallbackProcesses` | {'int': 8593} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
