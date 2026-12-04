# sandbox_telemetry_parse — 2026-12-04 13:53:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=907768 lines=2017
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2005 |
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
| `chromeBrowserPssKb` | {'int': 2005} |
| `chromeGpuPssKb` | {'int': 2005} |
| `chromeOtherPssKb` | {'int': 2005} |
| `chromeProcesses` | {'int': 2005} |
| `chromeProfiles` | {'int': 2005} |
| `chromeRendererMaxPssKb` | {'int': 2005} |
| `chromeRendererPssKb` | {'int': 2005} |
| `chromeRenderers` | {'int': 2005} |
| `chromeTabs` | {'int': 2005} |
| `chromeTabsProbedProfiles` | {'int': 2005} |
| `chromeUtilityPssKb` | {'int': 2005} |
| `desktopPssKb` | {'int': 2005} |
| `hostPssKb` | {'int': 2005} |
| `kind` | {'str': 2005} |
| `memAvailableKb` | {'int': 2005} |
| `memTotalKb` | {'int': 2005} |
| `otherPssKb` | {'int': 2005} |
| `processes` | {'int': 2005} |
| `pssFallbackProcesses` | {'int': 2005} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
