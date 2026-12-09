# sandbox_telemetry_parse — 2026-12-09 07:27:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3121327 lines=6911
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6897 |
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
| `chromeBrowserPssKb` | {'int': 6897} |
| `chromeGpuPssKb` | {'int': 6897} |
| `chromeOtherPssKb` | {'int': 6897} |
| `chromeProcesses` | {'int': 6897} |
| `chromeProfiles` | {'int': 6897} |
| `chromeRendererMaxPssKb` | {'int': 6897} |
| `chromeRendererPssKb` | {'int': 6897} |
| `chromeRenderers` | {'int': 6897} |
| `chromeTabs` | {'int': 6897} |
| `chromeTabsProbedProfiles` | {'int': 6897} |
| `chromeUtilityPssKb` | {'int': 6897} |
| `desktopPssKb` | {'int': 6897} |
| `hostPssKb` | {'int': 6897} |
| `kind` | {'str': 6897} |
| `memAvailableKb` | {'int': 6897} |
| `memTotalKb` | {'int': 6897} |
| `otherPssKb` | {'int': 6897} |
| `processes` | {'int': 6897} |
| `pssFallbackProcesses` | {'int': 6897} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
