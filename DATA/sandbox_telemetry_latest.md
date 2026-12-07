# sandbox_telemetry_parse — 2026-12-08 00:26:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2493204 lines=5521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5509 |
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
| `chromeBrowserPssKb` | {'int': 5509} |
| `chromeGpuPssKb` | {'int': 5509} |
| `chromeOtherPssKb` | {'int': 5509} |
| `chromeProcesses` | {'int': 5509} |
| `chromeProfiles` | {'int': 5509} |
| `chromeRendererMaxPssKb` | {'int': 5509} |
| `chromeRendererPssKb` | {'int': 5509} |
| `chromeRenderers` | {'int': 5509} |
| `chromeTabs` | {'int': 5509} |
| `chromeTabsProbedProfiles` | {'int': 5509} |
| `chromeUtilityPssKb` | {'int': 5509} |
| `desktopPssKb` | {'int': 5509} |
| `hostPssKb` | {'int': 5509} |
| `kind` | {'str': 5509} |
| `memAvailableKb` | {'int': 5509} |
| `memTotalKb` | {'int': 5509} |
| `otherPssKb` | {'int': 5509} |
| `processes` | {'int': 5509} |
| `pssFallbackProcesses` | {'int': 5509} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
