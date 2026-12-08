# sandbox_telemetry_parse — 2026-12-08 07:29:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2649821 lines=5867
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5855 |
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
| `chromeBrowserPssKb` | {'int': 5855} |
| `chromeGpuPssKb` | {'int': 5855} |
| `chromeOtherPssKb` | {'int': 5855} |
| `chromeProcesses` | {'int': 5855} |
| `chromeProfiles` | {'int': 5855} |
| `chromeRendererMaxPssKb` | {'int': 5855} |
| `chromeRendererPssKb` | {'int': 5855} |
| `chromeRenderers` | {'int': 5855} |
| `chromeTabs` | {'int': 5855} |
| `chromeTabsProbedProfiles` | {'int': 5855} |
| `chromeUtilityPssKb` | {'int': 5855} |
| `desktopPssKb` | {'int': 5855} |
| `hostPssKb` | {'int': 5855} |
| `kind` | {'str': 5855} |
| `memAvailableKb` | {'int': 5855} |
| `memTotalKb` | {'int': 5855} |
| `otherPssKb` | {'int': 5855} |
| `processes` | {'int': 5855} |
| `pssFallbackProcesses` | {'int': 5855} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
