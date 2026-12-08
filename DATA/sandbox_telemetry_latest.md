# sandbox_telemetry_parse — 2026-12-08 22:33:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2945878 lines=6523
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6509 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6509} |
| `chromeGpuPssKb` | {'int': 6509} |
| `chromeOtherPssKb` | {'int': 6509} |
| `chromeProcesses` | {'int': 6509} |
| `chromeProfiles` | {'int': 6509} |
| `chromeRendererMaxPssKb` | {'int': 6509} |
| `chromeRendererPssKb` | {'int': 6509} |
| `chromeRenderers` | {'int': 6509} |
| `chromeTabs` | {'int': 6509} |
| `chromeTabsProbedProfiles` | {'int': 6509} |
| `chromeUtilityPssKb` | {'int': 6509} |
| `desktopPssKb` | {'int': 6509} |
| `hostPssKb` | {'int': 6509} |
| `kind` | {'str': 6509} |
| `memAvailableKb` | {'int': 6509} |
| `memTotalKb` | {'int': 6509} |
| `otherPssKb` | {'int': 6509} |
| `processes` | {'int': 6509} |
| `pssFallbackProcesses` | {'int': 6509} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
