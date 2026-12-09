# sandbox_telemetry_parse — 2026-12-09 12:41:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3224435 lines=7139
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7125 |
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
| `chromeBrowserPssKb` | {'int': 7125} |
| `chromeGpuPssKb` | {'int': 7125} |
| `chromeOtherPssKb` | {'int': 7125} |
| `chromeProcesses` | {'int': 7125} |
| `chromeProfiles` | {'int': 7125} |
| `chromeRendererMaxPssKb` | {'int': 7125} |
| `chromeRendererPssKb` | {'int': 7125} |
| `chromeRenderers` | {'int': 7125} |
| `chromeTabs` | {'int': 7125} |
| `chromeTabsProbedProfiles` | {'int': 7125} |
| `chromeUtilityPssKb` | {'int': 7125} |
| `desktopPssKb` | {'int': 7125} |
| `hostPssKb` | {'int': 7125} |
| `kind` | {'str': 7125} |
| `memAvailableKb` | {'int': 7125} |
| `memTotalKb` | {'int': 7125} |
| `otherPssKb` | {'int': 7125} |
| `processes` | {'int': 7125} |
| `pssFallbackProcesses` | {'int': 7125} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
