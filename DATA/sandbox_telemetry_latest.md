# sandbox_telemetry_parse — 2026-12-06 00:34:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1544013 lines=3424
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3412 |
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
| `chromeBrowserPssKb` | {'int': 3412} |
| `chromeGpuPssKb` | {'int': 3412} |
| `chromeOtherPssKb` | {'int': 3412} |
| `chromeProcesses` | {'int': 3412} |
| `chromeProfiles` | {'int': 3412} |
| `chromeRendererMaxPssKb` | {'int': 3412} |
| `chromeRendererPssKb` | {'int': 3412} |
| `chromeRenderers` | {'int': 3412} |
| `chromeTabs` | {'int': 3412} |
| `chromeTabsProbedProfiles` | {'int': 3412} |
| `chromeUtilityPssKb` | {'int': 3412} |
| `desktopPssKb` | {'int': 3412} |
| `hostPssKb` | {'int': 3412} |
| `kind` | {'str': 3412} |
| `memAvailableKb` | {'int': 3412} |
| `memTotalKb` | {'int': 3412} |
| `otherPssKb` | {'int': 3412} |
| `processes` | {'int': 3412} |
| `pssFallbackProcesses` | {'int': 3412} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
