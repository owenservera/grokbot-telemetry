# sandbox_telemetry_parse — 2026-12-01 23:42:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2521694 lines=5582
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5572 |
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
| `chromeBrowserPssKb` | {'int': 5572} |
| `chromeGpuPssKb` | {'int': 5572} |
| `chromeOtherPssKb` | {'int': 5572} |
| `chromeProcesses` | {'int': 5572} |
| `chromeProfiles` | {'int': 5572} |
| `chromeRendererMaxPssKb` | {'int': 5572} |
| `chromeRendererPssKb` | {'int': 5572} |
| `chromeRenderers` | {'int': 5572} |
| `chromeTabs` | {'int': 5572} |
| `chromeTabsProbedProfiles` | {'int': 5572} |
| `chromeUtilityPssKb` | {'int': 5572} |
| `desktopPssKb` | {'int': 5572} |
| `hostPssKb` | {'int': 5572} |
| `kind` | {'str': 5572} |
| `memAvailableKb` | {'int': 5572} |
| `memTotalKb` | {'int': 5572} |
| `otherPssKb` | {'int': 5572} |
| `processes` | {'int': 5572} |
| `pssFallbackProcesses` | {'int': 5572} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
