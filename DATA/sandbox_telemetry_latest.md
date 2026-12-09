# sandbox_telemetry_parse — 2026-12-09 16:57:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3313746 lines=7338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7322 |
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
| `chromeBrowserPssKb` | {'int': 7322} |
| `chromeGpuPssKb` | {'int': 7322} |
| `chromeOtherPssKb` | {'int': 7322} |
| `chromeProcesses` | {'int': 7322} |
| `chromeProfiles` | {'int': 7322} |
| `chromeRendererMaxPssKb` | {'int': 7322} |
| `chromeRendererPssKb` | {'int': 7322} |
| `chromeRenderers` | {'int': 7322} |
| `chromeTabs` | {'int': 7322} |
| `chromeTabsProbedProfiles` | {'int': 7322} |
| `chromeUtilityPssKb` | {'int': 7322} |
| `desktopPssKb` | {'int': 7322} |
| `hostPssKb` | {'int': 7322} |
| `kind` | {'str': 7322} |
| `memAvailableKb` | {'int': 7322} |
| `memTotalKb` | {'int': 7322} |
| `otherPssKb` | {'int': 7322} |
| `processes` | {'int': 7322} |
| `pssFallbackProcesses` | {'int': 7322} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
