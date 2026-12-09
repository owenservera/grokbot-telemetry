# sandbox_telemetry_parse — 2026-12-09 14:32:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3261521 lines=7221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7207 |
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
| `chromeBrowserPssKb` | {'int': 7207} |
| `chromeGpuPssKb` | {'int': 7207} |
| `chromeOtherPssKb` | {'int': 7207} |
| `chromeProcesses` | {'int': 7207} |
| `chromeProfiles` | {'int': 7207} |
| `chromeRendererMaxPssKb` | {'int': 7207} |
| `chromeRendererPssKb` | {'int': 7207} |
| `chromeRenderers` | {'int': 7207} |
| `chromeTabs` | {'int': 7207} |
| `chromeTabsProbedProfiles` | {'int': 7207} |
| `chromeUtilityPssKb` | {'int': 7207} |
| `desktopPssKb` | {'int': 7207} |
| `hostPssKb` | {'int': 7207} |
| `kind` | {'str': 7207} |
| `memAvailableKb` | {'int': 7207} |
| `memTotalKb` | {'int': 7207} |
| `otherPssKb` | {'int': 7207} |
| `processes` | {'int': 7207} |
| `pssFallbackProcesses` | {'int': 7207} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
