# sandbox_telemetry_parse — 2026-12-10 17:26:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3807319 lines=8430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8412 |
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
| `chromeBrowserPssKb` | {'int': 8412} |
| `chromeGpuPssKb` | {'int': 8412} |
| `chromeOtherPssKb` | {'int': 8412} |
| `chromeProcesses` | {'int': 8412} |
| `chromeProfiles` | {'int': 8412} |
| `chromeRendererMaxPssKb` | {'int': 8412} |
| `chromeRendererPssKb` | {'int': 8412} |
| `chromeRenderers` | {'int': 8412} |
| `chromeTabs` | {'int': 8412} |
| `chromeTabsProbedProfiles` | {'int': 8412} |
| `chromeUtilityPssKb` | {'int': 8412} |
| `desktopPssKb` | {'int': 8412} |
| `hostPssKb` | {'int': 8412} |
| `kind` | {'str': 8412} |
| `memAvailableKb` | {'int': 8412} |
| `memTotalKb` | {'int': 8412} |
| `otherPssKb` | {'int': 8412} |
| `processes` | {'int': 8412} |
| `pssFallbackProcesses` | {'int': 8412} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
