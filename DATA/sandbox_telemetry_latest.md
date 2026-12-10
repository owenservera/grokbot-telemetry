# sandbox_telemetry_parse — 2026-12-10 03:23:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3516952 lines=7787
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7771 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7771} |
| `chromeGpuPssKb` | {'int': 7771} |
| `chromeOtherPssKb` | {'int': 7771} |
| `chromeProcesses` | {'int': 7771} |
| `chromeProfiles` | {'int': 7771} |
| `chromeRendererMaxPssKb` | {'int': 7771} |
| `chromeRendererPssKb` | {'int': 7771} |
| `chromeRenderers` | {'int': 7771} |
| `chromeTabs` | {'int': 7771} |
| `chromeTabsProbedProfiles` | {'int': 7771} |
| `chromeUtilityPssKb` | {'int': 7771} |
| `desktopPssKb` | {'int': 7771} |
| `hostPssKb` | {'int': 7771} |
| `kind` | {'str': 7771} |
| `memAvailableKb` | {'int': 7771} |
| `memTotalKb` | {'int': 7771} |
| `otherPssKb` | {'int': 7771} |
| `processes` | {'int': 7771} |
| `pssFallbackProcesses` | {'int': 7771} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
