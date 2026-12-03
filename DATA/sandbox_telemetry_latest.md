# sandbox_telemetry_parse — 2026-12-03 14:17:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=453981 lines=1012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1002 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1002} |
| `chromeGpuPssKb` | {'int': 1002} |
| `chromeOtherPssKb` | {'int': 1002} |
| `chromeProcesses` | {'int': 1002} |
| `chromeProfiles` | {'int': 1002} |
| `chromeRendererMaxPssKb` | {'int': 1002} |
| `chromeRendererPssKb` | {'int': 1002} |
| `chromeRenderers` | {'int': 1002} |
| `chromeTabs` | {'int': 1002} |
| `chromeTabsProbedProfiles` | {'int': 1002} |
| `chromeUtilityPssKb` | {'int': 1002} |
| `desktopPssKb` | {'int': 1002} |
| `hostPssKb` | {'int': 1002} |
| `kind` | {'str': 1002} |
| `memAvailableKb` | {'int': 1002} |
| `memTotalKb` | {'int': 1002} |
| `otherPssKb` | {'int': 1002} |
| `processes` | {'int': 1002} |
| `pssFallbackProcesses` | {'int': 1002} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
