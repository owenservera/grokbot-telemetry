# sandbox_telemetry_parse — 2026-11-29 22:42:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1592490 lines=3526
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3518 |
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
| `chromeBrowserPssKb` | {'int': 3518} |
| `chromeGpuPssKb` | {'int': 3518} |
| `chromeOtherPssKb` | {'int': 3518} |
| `chromeProcesses` | {'int': 3518} |
| `chromeProfiles` | {'int': 3518} |
| `chromeRendererMaxPssKb` | {'int': 3518} |
| `chromeRendererPssKb` | {'int': 3518} |
| `chromeRenderers` | {'int': 3518} |
| `chromeTabs` | {'int': 3518} |
| `chromeTabsProbedProfiles` | {'int': 3518} |
| `chromeUtilityPssKb` | {'int': 3518} |
| `desktopPssKb` | {'int': 3518} |
| `hostPssKb` | {'int': 3518} |
| `kind` | {'str': 3518} |
| `memAvailableKb` | {'int': 3518} |
| `memTotalKb` | {'int': 3518} |
| `otherPssKb` | {'int': 3518} |
| `processes` | {'int': 3518} |
| `pssFallbackProcesses` | {'int': 3518} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
