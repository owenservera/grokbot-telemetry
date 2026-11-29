# sandbox_telemetry_parse — 2026-11-29 22:30:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1588418 lines=3517
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3509 |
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
| `chromeBrowserPssKb` | {'int': 3509} |
| `chromeGpuPssKb` | {'int': 3509} |
| `chromeOtherPssKb` | {'int': 3509} |
| `chromeProcesses` | {'int': 3509} |
| `chromeProfiles` | {'int': 3509} |
| `chromeRendererMaxPssKb` | {'int': 3509} |
| `chromeRendererPssKb` | {'int': 3509} |
| `chromeRenderers` | {'int': 3509} |
| `chromeTabs` | {'int': 3509} |
| `chromeTabsProbedProfiles` | {'int': 3509} |
| `chromeUtilityPssKb` | {'int': 3509} |
| `desktopPssKb` | {'int': 3509} |
| `hostPssKb` | {'int': 3509} |
| `kind` | {'str': 3509} |
| `memAvailableKb` | {'int': 3509} |
| `memTotalKb` | {'int': 3509} |
| `otherPssKb` | {'int': 3509} |
| `processes` | {'int': 3509} |
| `pssFallbackProcesses` | {'int': 3509} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
