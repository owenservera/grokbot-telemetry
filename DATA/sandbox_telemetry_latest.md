# sandbox_telemetry_parse — 2026-12-06 17:17:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1858858 lines=4120
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4108 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4108} |
| `chromeGpuPssKb` | {'int': 4108} |
| `chromeOtherPssKb` | {'int': 4108} |
| `chromeProcesses` | {'int': 4108} |
| `chromeProfiles` | {'int': 4108} |
| `chromeRendererMaxPssKb` | {'int': 4108} |
| `chromeRendererPssKb` | {'int': 4108} |
| `chromeRenderers` | {'int': 4108} |
| `chromeTabs` | {'int': 4108} |
| `chromeTabsProbedProfiles` | {'int': 4108} |
| `chromeUtilityPssKb` | {'int': 4108} |
| `desktopPssKb` | {'int': 4108} |
| `hostPssKb` | {'int': 4108} |
| `kind` | {'str': 4108} |
| `memAvailableKb` | {'int': 4108} |
| `memTotalKb` | {'int': 4108} |
| `otherPssKb` | {'int': 4108} |
| `processes` | {'int': 4108} |
| `pssFallbackProcesses` | {'int': 4108} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
