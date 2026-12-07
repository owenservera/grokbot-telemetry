# sandbox_telemetry_parse — 2026-12-07 07:35:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2145384 lines=4753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4741 |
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
| `chromeBrowserPssKb` | {'int': 4741} |
| `chromeGpuPssKb` | {'int': 4741} |
| `chromeOtherPssKb` | {'int': 4741} |
| `chromeProcesses` | {'int': 4741} |
| `chromeProfiles` | {'int': 4741} |
| `chromeRendererMaxPssKb` | {'int': 4741} |
| `chromeRendererPssKb` | {'int': 4741} |
| `chromeRenderers` | {'int': 4741} |
| `chromeTabs` | {'int': 4741} |
| `chromeTabsProbedProfiles` | {'int': 4741} |
| `chromeUtilityPssKb` | {'int': 4741} |
| `desktopPssKb` | {'int': 4741} |
| `hostPssKb` | {'int': 4741} |
| `kind` | {'str': 4741} |
| `memAvailableKb` | {'int': 4741} |
| `memTotalKb` | {'int': 4741} |
| `otherPssKb` | {'int': 4741} |
| `processes` | {'int': 4741} |
| `pssFallbackProcesses` | {'int': 4741} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
