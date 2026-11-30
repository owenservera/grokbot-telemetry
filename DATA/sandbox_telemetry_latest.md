# sandbox_telemetry_parse — 2026-11-30 13:47:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1880663 lines=4163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4155 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4155} |
| `chromeGpuPssKb` | {'int': 4155} |
| `chromeOtherPssKb` | {'int': 4155} |
| `chromeProcesses` | {'int': 4155} |
| `chromeProfiles` | {'int': 4155} |
| `chromeRendererMaxPssKb` | {'int': 4155} |
| `chromeRendererPssKb` | {'int': 4155} |
| `chromeRenderers` | {'int': 4155} |
| `chromeTabs` | {'int': 4155} |
| `chromeTabsProbedProfiles` | {'int': 4155} |
| `chromeUtilityPssKb` | {'int': 4155} |
| `desktopPssKb` | {'int': 4155} |
| `hostPssKb` | {'int': 4155} |
| `kind` | {'str': 4155} |
| `memAvailableKb` | {'int': 4155} |
| `memTotalKb` | {'int': 4155} |
| `otherPssKb` | {'int': 4155} |
| `processes` | {'int': 4155} |
| `pssFallbackProcesses` | {'int': 4155} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
