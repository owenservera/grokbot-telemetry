# sandbox_telemetry_parse — 2026-12-08 05:49:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2615460 lines=5791
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5779 |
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
| `chromeBrowserPssKb` | {'int': 5779} |
| `chromeGpuPssKb` | {'int': 5779} |
| `chromeOtherPssKb` | {'int': 5779} |
| `chromeProcesses` | {'int': 5779} |
| `chromeProfiles` | {'int': 5779} |
| `chromeRendererMaxPssKb` | {'int': 5779} |
| `chromeRendererPssKb` | {'int': 5779} |
| `chromeRenderers` | {'int': 5779} |
| `chromeTabs` | {'int': 5779} |
| `chromeTabsProbedProfiles` | {'int': 5779} |
| `chromeUtilityPssKb` | {'int': 5779} |
| `desktopPssKb` | {'int': 5779} |
| `hostPssKb` | {'int': 5779} |
| `kind` | {'str': 5779} |
| `memAvailableKb` | {'int': 5779} |
| `memTotalKb` | {'int': 5779} |
| `otherPssKb` | {'int': 5779} |
| `processes` | {'int': 5779} |
| `pssFallbackProcesses` | {'int': 5779} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
