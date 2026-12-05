# sandbox_telemetry_parse — 2026-12-05 14:48:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1361774 lines=3021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3009 |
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
| `chromeBrowserPssKb` | {'int': 3009} |
| `chromeGpuPssKb` | {'int': 3009} |
| `chromeOtherPssKb` | {'int': 3009} |
| `chromeProcesses` | {'int': 3009} |
| `chromeProfiles` | {'int': 3009} |
| `chromeRendererMaxPssKb` | {'int': 3009} |
| `chromeRendererPssKb` | {'int': 3009} |
| `chromeRenderers` | {'int': 3009} |
| `chromeTabs` | {'int': 3009} |
| `chromeTabsProbedProfiles` | {'int': 3009} |
| `chromeUtilityPssKb` | {'int': 3009} |
| `desktopPssKb` | {'int': 3009} |
| `hostPssKb` | {'int': 3009} |
| `kind` | {'str': 3009} |
| `memAvailableKb` | {'int': 3009} |
| `memTotalKb` | {'int': 3009} |
| `otherPssKb` | {'int': 3009} |
| `processes` | {'int': 3009} |
| `pssFallbackProcesses` | {'int': 3009} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
