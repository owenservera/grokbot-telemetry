# sandbox_telemetry_parse — 2026-12-01 13:18:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2330216 lines=5157
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5149 |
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
| `chromeBrowserPssKb` | {'int': 5149} |
| `chromeGpuPssKb` | {'int': 5149} |
| `chromeOtherPssKb` | {'int': 5149} |
| `chromeProcesses` | {'int': 5149} |
| `chromeProfiles` | {'int': 5149} |
| `chromeRendererMaxPssKb` | {'int': 5149} |
| `chromeRendererPssKb` | {'int': 5149} |
| `chromeRenderers` | {'int': 5149} |
| `chromeTabs` | {'int': 5149} |
| `chromeTabsProbedProfiles` | {'int': 5149} |
| `chromeUtilityPssKb` | {'int': 5149} |
| `desktopPssKb` | {'int': 5149} |
| `hostPssKb` | {'int': 5149} |
| `kind` | {'str': 5149} |
| `memAvailableKb` | {'int': 5149} |
| `memTotalKb` | {'int': 5149} |
| `otherPssKb` | {'int': 5149} |
| `processes` | {'int': 5149} |
| `pssFallbackProcesses` | {'int': 5149} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
