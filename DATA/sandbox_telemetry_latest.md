# sandbox_telemetry_parse — 2026-12-08 10:53:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2717681 lines=6017
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6005 |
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
| `chromeBrowserPssKb` | {'int': 6005} |
| `chromeGpuPssKb` | {'int': 6005} |
| `chromeOtherPssKb` | {'int': 6005} |
| `chromeProcesses` | {'int': 6005} |
| `chromeProfiles` | {'int': 6005} |
| `chromeRendererMaxPssKb` | {'int': 6005} |
| `chromeRendererPssKb` | {'int': 6005} |
| `chromeRenderers` | {'int': 6005} |
| `chromeTabs` | {'int': 6005} |
| `chromeTabsProbedProfiles` | {'int': 6005} |
| `chromeUtilityPssKb` | {'int': 6005} |
| `desktopPssKb` | {'int': 6005} |
| `hostPssKb` | {'int': 6005} |
| `kind` | {'str': 6005} |
| `memAvailableKb` | {'int': 6005} |
| `memTotalKb` | {'int': 6005} |
| `otherPssKb` | {'int': 6005} |
| `processes` | {'int': 6005} |
| `pssFallbackProcesses` | {'int': 6005} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
