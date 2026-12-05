# sandbox_telemetry_parse — 2026-12-05 09:14:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1266348 lines=2810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2798 |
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
| `chromeBrowserPssKb` | {'int': 2798} |
| `chromeGpuPssKb` | {'int': 2798} |
| `chromeOtherPssKb` | {'int': 2798} |
| `chromeProcesses` | {'int': 2798} |
| `chromeProfiles` | {'int': 2798} |
| `chromeRendererMaxPssKb` | {'int': 2798} |
| `chromeRendererPssKb` | {'int': 2798} |
| `chromeRenderers` | {'int': 2798} |
| `chromeTabs` | {'int': 2798} |
| `chromeTabsProbedProfiles` | {'int': 2798} |
| `chromeUtilityPssKb` | {'int': 2798} |
| `desktopPssKb` | {'int': 2798} |
| `hostPssKb` | {'int': 2798} |
| `kind` | {'str': 2798} |
| `memAvailableKb` | {'int': 2798} |
| `memTotalKb` | {'int': 2798} |
| `otherPssKb` | {'int': 2798} |
| `processes` | {'int': 2798} |
| `pssFallbackProcesses` | {'int': 2798} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
