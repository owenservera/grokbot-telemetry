# sandbox_telemetry_parse — 2026-12-10 23:48:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3938661 lines=8720
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8702 |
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
| `chromeBrowserPssKb` | {'int': 8702} |
| `chromeGpuPssKb` | {'int': 8702} |
| `chromeOtherPssKb` | {'int': 8702} |
| `chromeProcesses` | {'int': 8702} |
| `chromeProfiles` | {'int': 8702} |
| `chromeRendererMaxPssKb` | {'int': 8702} |
| `chromeRendererPssKb` | {'int': 8702} |
| `chromeRenderers` | {'int': 8702} |
| `chromeTabs` | {'int': 8702} |
| `chromeTabsProbedProfiles` | {'int': 8702} |
| `chromeUtilityPssKb` | {'int': 8702} |
| `desktopPssKb` | {'int': 8702} |
| `hostPssKb` | {'int': 8702} |
| `kind` | {'str': 8702} |
| `memAvailableKb` | {'int': 8702} |
| `memTotalKb` | {'int': 8702} |
| `otherPssKb` | {'int': 8702} |
| `processes` | {'int': 8702} |
| `pssFallbackProcesses` | {'int': 8702} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
