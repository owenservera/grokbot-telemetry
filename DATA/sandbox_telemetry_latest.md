# sandbox_telemetry_parse — 2026-11-29 19:08:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1521884 lines=3370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3362 |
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
| `chromeBrowserPssKb` | {'int': 3362} |
| `chromeGpuPssKb` | {'int': 3362} |
| `chromeOtherPssKb` | {'int': 3362} |
| `chromeProcesses` | {'int': 3362} |
| `chromeProfiles` | {'int': 3362} |
| `chromeRendererMaxPssKb` | {'int': 3362} |
| `chromeRendererPssKb` | {'int': 3362} |
| `chromeRenderers` | {'int': 3362} |
| `chromeTabs` | {'int': 3362} |
| `chromeTabsProbedProfiles` | {'int': 3362} |
| `chromeUtilityPssKb` | {'int': 3362} |
| `desktopPssKb` | {'int': 3362} |
| `hostPssKb` | {'int': 3362} |
| `kind` | {'str': 3362} |
| `memAvailableKb` | {'int': 3362} |
| `memTotalKb` | {'int': 3362} |
| `otherPssKb` | {'int': 3362} |
| `processes` | {'int': 3362} |
| `pssFallbackProcesses` | {'int': 3362} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
