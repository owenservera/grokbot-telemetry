# sandbox_telemetry_parse — 2026-12-09 18:36:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3344097 lines=7405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7389 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7389} |
| `chromeGpuPssKb` | {'int': 7389} |
| `chromeOtherPssKb` | {'int': 7389} |
| `chromeProcesses` | {'int': 7389} |
| `chromeProfiles` | {'int': 7389} |
| `chromeRendererMaxPssKb` | {'int': 7389} |
| `chromeRendererPssKb` | {'int': 7389} |
| `chromeRenderers` | {'int': 7389} |
| `chromeTabs` | {'int': 7389} |
| `chromeTabsProbedProfiles` | {'int': 7389} |
| `chromeUtilityPssKb` | {'int': 7389} |
| `desktopPssKb` | {'int': 7389} |
| `hostPssKb` | {'int': 7389} |
| `kind` | {'str': 7389} |
| `memAvailableKb` | {'int': 7389} |
| `memTotalKb` | {'int': 7389} |
| `otherPssKb` | {'int': 7389} |
| `processes` | {'int': 7389} |
| `pssFallbackProcesses` | {'int': 7389} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
