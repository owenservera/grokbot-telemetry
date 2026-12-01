# sandbox_telemetry_parse — 2026-12-01 04:59:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2175586 lines=4815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4807 |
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
| `chromeBrowserPssKb` | {'int': 4807} |
| `chromeGpuPssKb` | {'int': 4807} |
| `chromeOtherPssKb` | {'int': 4807} |
| `chromeProcesses` | {'int': 4807} |
| `chromeProfiles` | {'int': 4807} |
| `chromeRendererMaxPssKb` | {'int': 4807} |
| `chromeRendererPssKb` | {'int': 4807} |
| `chromeRenderers` | {'int': 4807} |
| `chromeTabs` | {'int': 4807} |
| `chromeTabsProbedProfiles` | {'int': 4807} |
| `chromeUtilityPssKb` | {'int': 4807} |
| `desktopPssKb` | {'int': 4807} |
| `hostPssKb` | {'int': 4807} |
| `kind` | {'str': 4807} |
| `memAvailableKb` | {'int': 4807} |
| `memTotalKb` | {'int': 4807} |
| `otherPssKb` | {'int': 4807} |
| `processes` | {'int': 4807} |
| `pssFallbackProcesses` | {'int': 4807} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
