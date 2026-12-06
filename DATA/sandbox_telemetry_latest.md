# sandbox_telemetry_parse — 2026-12-06 23:34:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1988720 lines=4407
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4395 |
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
| `chromeBrowserPssKb` | {'int': 4395} |
| `chromeGpuPssKb` | {'int': 4395} |
| `chromeOtherPssKb` | {'int': 4395} |
| `chromeProcesses` | {'int': 4395} |
| `chromeProfiles` | {'int': 4395} |
| `chromeRendererMaxPssKb` | {'int': 4395} |
| `chromeRendererPssKb` | {'int': 4395} |
| `chromeRenderers` | {'int': 4395} |
| `chromeTabs` | {'int': 4395} |
| `chromeTabsProbedProfiles` | {'int': 4395} |
| `chromeUtilityPssKb` | {'int': 4395} |
| `desktopPssKb` | {'int': 4395} |
| `hostPssKb` | {'int': 4395} |
| `kind` | {'str': 4395} |
| `memAvailableKb` | {'int': 4395} |
| `memTotalKb` | {'int': 4395} |
| `otherPssKb` | {'int': 4395} |
| `processes` | {'int': 4395} |
| `pssFallbackProcesses` | {'int': 4395} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
