# sandbox_telemetry_parse — 2026-11-30 21:24:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2034494 lines=4503
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4495 |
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
| `chromeBrowserPssKb` | {'int': 4495} |
| `chromeGpuPssKb` | {'int': 4495} |
| `chromeOtherPssKb` | {'int': 4495} |
| `chromeProcesses` | {'int': 4495} |
| `chromeProfiles` | {'int': 4495} |
| `chromeRendererMaxPssKb` | {'int': 4495} |
| `chromeRendererPssKb` | {'int': 4495} |
| `chromeRenderers` | {'int': 4495} |
| `chromeTabs` | {'int': 4495} |
| `chromeTabsProbedProfiles` | {'int': 4495} |
| `chromeUtilityPssKb` | {'int': 4495} |
| `desktopPssKb` | {'int': 4495} |
| `hostPssKb` | {'int': 4495} |
| `kind` | {'str': 4495} |
| `memAvailableKb` | {'int': 4495} |
| `memTotalKb` | {'int': 4495} |
| `otherPssKb` | {'int': 4495} |
| `processes` | {'int': 4495} |
| `pssFallbackProcesses` | {'int': 4495} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
