# sandbox_telemetry_parse — 2026-12-09 19:27:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3360405 lines=7441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7425 |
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
| `chromeBrowserPssKb` | {'int': 7425} |
| `chromeGpuPssKb` | {'int': 7425} |
| `chromeOtherPssKb` | {'int': 7425} |
| `chromeProcesses` | {'int': 7425} |
| `chromeProfiles` | {'int': 7425} |
| `chromeRendererMaxPssKb` | {'int': 7425} |
| `chromeRendererPssKb` | {'int': 7425} |
| `chromeRenderers` | {'int': 7425} |
| `chromeTabs` | {'int': 7425} |
| `chromeTabsProbedProfiles` | {'int': 7425} |
| `chromeUtilityPssKb` | {'int': 7425} |
| `desktopPssKb` | {'int': 7425} |
| `hostPssKb` | {'int': 7425} |
| `kind` | {'str': 7425} |
| `memAvailableKb` | {'int': 7425} |
| `memTotalKb` | {'int': 7425} |
| `otherPssKb` | {'int': 7425} |
| `processes` | {'int': 7425} |
| `pssFallbackProcesses` | {'int': 7425} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
