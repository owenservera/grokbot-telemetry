# sandbox_telemetry_parse — 2026-12-06 11:40:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1754347 lines=3889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3877 |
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
| `chromeBrowserPssKb` | {'int': 3877} |
| `chromeGpuPssKb` | {'int': 3877} |
| `chromeOtherPssKb` | {'int': 3877} |
| `chromeProcesses` | {'int': 3877} |
| `chromeProfiles` | {'int': 3877} |
| `chromeRendererMaxPssKb` | {'int': 3877} |
| `chromeRendererPssKb` | {'int': 3877} |
| `chromeRenderers` | {'int': 3877} |
| `chromeTabs` | {'int': 3877} |
| `chromeTabsProbedProfiles` | {'int': 3877} |
| `chromeUtilityPssKb` | {'int': 3877} |
| `desktopPssKb` | {'int': 3877} |
| `hostPssKb` | {'int': 3877} |
| `kind` | {'str': 3877} |
| `memAvailableKb` | {'int': 3877} |
| `memTotalKb` | {'int': 3877} |
| `otherPssKb` | {'int': 3877} |
| `processes` | {'int': 3877} |
| `pssFallbackProcesses` | {'int': 3877} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
