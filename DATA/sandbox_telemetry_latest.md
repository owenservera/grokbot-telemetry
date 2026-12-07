# sandbox_telemetry_parse — 2026-12-07 23:41:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2475098 lines=5481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5469 |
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
| `chromeBrowserPssKb` | {'int': 5469} |
| `chromeGpuPssKb` | {'int': 5469} |
| `chromeOtherPssKb` | {'int': 5469} |
| `chromeProcesses` | {'int': 5469} |
| `chromeProfiles` | {'int': 5469} |
| `chromeRendererMaxPssKb` | {'int': 5469} |
| `chromeRendererPssKb` | {'int': 5469} |
| `chromeRenderers` | {'int': 5469} |
| `chromeTabs` | {'int': 5469} |
| `chromeTabsProbedProfiles` | {'int': 5469} |
| `chromeUtilityPssKb` | {'int': 5469} |
| `desktopPssKb` | {'int': 5469} |
| `hostPssKb` | {'int': 5469} |
| `kind` | {'str': 5469} |
| `memAvailableKb` | {'int': 5469} |
| `memTotalKb` | {'int': 5469} |
| `otherPssKb` | {'int': 5469} |
| `processes` | {'int': 5469} |
| `pssFallbackProcesses` | {'int': 5469} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
