# sandbox_telemetry_parse — 2026-12-10 14:43:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3751918 lines=8306
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8290 |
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
| `chromeBrowserPssKb` | {'int': 8290} |
| `chromeGpuPssKb` | {'int': 8290} |
| `chromeOtherPssKb` | {'int': 8290} |
| `chromeProcesses` | {'int': 8290} |
| `chromeProfiles` | {'int': 8290} |
| `chromeRendererMaxPssKb` | {'int': 8290} |
| `chromeRendererPssKb` | {'int': 8290} |
| `chromeRenderers` | {'int': 8290} |
| `chromeTabs` | {'int': 8290} |
| `chromeTabsProbedProfiles` | {'int': 8290} |
| `chromeUtilityPssKb` | {'int': 8290} |
| `desktopPssKb` | {'int': 8290} |
| `hostPssKb` | {'int': 8290} |
| `kind` | {'str': 8290} |
| `memAvailableKb` | {'int': 8290} |
| `memTotalKb` | {'int': 8290} |
| `otherPssKb` | {'int': 8290} |
| `processes` | {'int': 8290} |
| `pssFallbackProcesses` | {'int': 8290} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
