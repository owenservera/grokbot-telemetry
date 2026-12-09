# sandbox_telemetry_parse — 2026-12-09 19:12:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3354516 lines=7428
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7412 |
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
| `chromeBrowserPssKb` | {'int': 7412} |
| `chromeGpuPssKb` | {'int': 7412} |
| `chromeOtherPssKb` | {'int': 7412} |
| `chromeProcesses` | {'int': 7412} |
| `chromeProfiles` | {'int': 7412} |
| `chromeRendererMaxPssKb` | {'int': 7412} |
| `chromeRendererPssKb` | {'int': 7412} |
| `chromeRenderers` | {'int': 7412} |
| `chromeTabs` | {'int': 7412} |
| `chromeTabsProbedProfiles` | {'int': 7412} |
| `chromeUtilityPssKb` | {'int': 7412} |
| `desktopPssKb` | {'int': 7412} |
| `hostPssKb` | {'int': 7412} |
| `kind` | {'str': 7412} |
| `memAvailableKb` | {'int': 7412} |
| `memTotalKb` | {'int': 7412} |
| `otherPssKb` | {'int': 7412} |
| `processes` | {'int': 7412} |
| `pssFallbackProcesses` | {'int': 7412} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
