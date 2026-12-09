# sandbox_telemetry_parse — 2026-12-09 20:06:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3373089 lines=7469
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7453 |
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
| `chromeBrowserPssKb` | {'int': 7453} |
| `chromeGpuPssKb` | {'int': 7453} |
| `chromeOtherPssKb` | {'int': 7453} |
| `chromeProcesses` | {'int': 7453} |
| `chromeProfiles` | {'int': 7453} |
| `chromeRendererMaxPssKb` | {'int': 7453} |
| `chromeRendererPssKb` | {'int': 7453} |
| `chromeRenderers` | {'int': 7453} |
| `chromeTabs` | {'int': 7453} |
| `chromeTabsProbedProfiles` | {'int': 7453} |
| `chromeUtilityPssKb` | {'int': 7453} |
| `desktopPssKb` | {'int': 7453} |
| `hostPssKb` | {'int': 7453} |
| `kind` | {'str': 7453} |
| `memAvailableKb` | {'int': 7453} |
| `memTotalKb` | {'int': 7453} |
| `otherPssKb` | {'int': 7453} |
| `processes` | {'int': 7453} |
| `pssFallbackProcesses` | {'int': 7453} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
