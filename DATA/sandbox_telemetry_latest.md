# sandbox_telemetry_parse — 2026-12-10 18:54:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3836303 lines=8494
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8476 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8476} |
| `chromeGpuPssKb` | {'int': 8476} |
| `chromeOtherPssKb` | {'int': 8476} |
| `chromeProcesses` | {'int': 8476} |
| `chromeProfiles` | {'int': 8476} |
| `chromeRendererMaxPssKb` | {'int': 8476} |
| `chromeRendererPssKb` | {'int': 8476} |
| `chromeRenderers` | {'int': 8476} |
| `chromeTabs` | {'int': 8476} |
| `chromeTabsProbedProfiles` | {'int': 8476} |
| `chromeUtilityPssKb` | {'int': 8476} |
| `desktopPssKb` | {'int': 8476} |
| `hostPssKb` | {'int': 8476} |
| `kind` | {'str': 8476} |
| `memAvailableKb` | {'int': 8476} |
| `memTotalKb` | {'int': 8476} |
| `otherPssKb` | {'int': 8476} |
| `processes` | {'int': 8476} |
| `pssFallbackProcesses` | {'int': 8476} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
