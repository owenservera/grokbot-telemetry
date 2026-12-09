# sandbox_telemetry_parse — 2026-12-09 14:36:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3263329 lines=7225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7211 |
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
| `chromeBrowserPssKb` | {'int': 7211} |
| `chromeGpuPssKb` | {'int': 7211} |
| `chromeOtherPssKb` | {'int': 7211} |
| `chromeProcesses` | {'int': 7211} |
| `chromeProfiles` | {'int': 7211} |
| `chromeRendererMaxPssKb` | {'int': 7211} |
| `chromeRendererPssKb` | {'int': 7211} |
| `chromeRenderers` | {'int': 7211} |
| `chromeTabs` | {'int': 7211} |
| `chromeTabsProbedProfiles` | {'int': 7211} |
| `chromeUtilityPssKb` | {'int': 7211} |
| `desktopPssKb` | {'int': 7211} |
| `hostPssKb` | {'int': 7211} |
| `kind` | {'str': 7211} |
| `memAvailableKb` | {'int': 7211} |
| `memTotalKb` | {'int': 7211} |
| `otherPssKb` | {'int': 7211} |
| `processes` | {'int': 7211} |
| `pssFallbackProcesses` | {'int': 7211} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
