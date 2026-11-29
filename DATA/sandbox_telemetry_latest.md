# sandbox_telemetry_parse — 2026-11-29 23:40:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1610593 lines=3566
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3558 |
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
| `chromeBrowserPssKb` | {'int': 3558} |
| `chromeGpuPssKb` | {'int': 3558} |
| `chromeOtherPssKb` | {'int': 3558} |
| `chromeProcesses` | {'int': 3558} |
| `chromeProfiles` | {'int': 3558} |
| `chromeRendererMaxPssKb` | {'int': 3558} |
| `chromeRendererPssKb` | {'int': 3558} |
| `chromeRenderers` | {'int': 3558} |
| `chromeTabs` | {'int': 3558} |
| `chromeTabsProbedProfiles` | {'int': 3558} |
| `chromeUtilityPssKb` | {'int': 3558} |
| `desktopPssKb` | {'int': 3558} |
| `hostPssKb` | {'int': 3558} |
| `kind` | {'str': 3558} |
| `memAvailableKb` | {'int': 3558} |
| `memTotalKb` | {'int': 3558} |
| `otherPssKb` | {'int': 3558} |
| `processes` | {'int': 3558} |
| `pssFallbackProcesses` | {'int': 3558} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
