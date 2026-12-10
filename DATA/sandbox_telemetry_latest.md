# sandbox_telemetry_parse — 2026-12-10 02:55:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3504745 lines=7760
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7744 |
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
| `chromeBrowserPssKb` | {'int': 7744} |
| `chromeGpuPssKb` | {'int': 7744} |
| `chromeOtherPssKb` | {'int': 7744} |
| `chromeProcesses` | {'int': 7744} |
| `chromeProfiles` | {'int': 7744} |
| `chromeRendererMaxPssKb` | {'int': 7744} |
| `chromeRendererPssKb` | {'int': 7744} |
| `chromeRenderers` | {'int': 7744} |
| `chromeTabs` | {'int': 7744} |
| `chromeTabsProbedProfiles` | {'int': 7744} |
| `chromeUtilityPssKb` | {'int': 7744} |
| `desktopPssKb` | {'int': 7744} |
| `hostPssKb` | {'int': 7744} |
| `kind` | {'str': 7744} |
| `memAvailableKb` | {'int': 7744} |
| `memTotalKb` | {'int': 7744} |
| `otherPssKb` | {'int': 7744} |
| `processes` | {'int': 7744} |
| `pssFallbackProcesses` | {'int': 7744} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
