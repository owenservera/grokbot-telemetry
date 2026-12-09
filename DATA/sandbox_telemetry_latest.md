# sandbox_telemetry_parse — 2026-12-09 06:35:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3103696 lines=6872
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6858 |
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
| `chromeBrowserPssKb` | {'int': 6858} |
| `chromeGpuPssKb` | {'int': 6858} |
| `chromeOtherPssKb` | {'int': 6858} |
| `chromeProcesses` | {'int': 6858} |
| `chromeProfiles` | {'int': 6858} |
| `chromeRendererMaxPssKb` | {'int': 6858} |
| `chromeRendererPssKb` | {'int': 6858} |
| `chromeRenderers` | {'int': 6858} |
| `chromeTabs` | {'int': 6858} |
| `chromeTabsProbedProfiles` | {'int': 6858} |
| `chromeUtilityPssKb` | {'int': 6858} |
| `desktopPssKb` | {'int': 6858} |
| `hostPssKb` | {'int': 6858} |
| `kind` | {'str': 6858} |
| `memAvailableKb` | {'int': 6858} |
| `memTotalKb` | {'int': 6858} |
| `otherPssKb` | {'int': 6858} |
| `processes` | {'int': 6858} |
| `pssFallbackProcesses` | {'int': 6858} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
