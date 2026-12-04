# sandbox_telemetry_parse — 2026-12-04 14:30:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=923600 lines=2052
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2040 |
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
| `chromeBrowserPssKb` | {'int': 2040} |
| `chromeGpuPssKb` | {'int': 2040} |
| `chromeOtherPssKb` | {'int': 2040} |
| `chromeProcesses` | {'int': 2040} |
| `chromeProfiles` | {'int': 2040} |
| `chromeRendererMaxPssKb` | {'int': 2040} |
| `chromeRendererPssKb` | {'int': 2040} |
| `chromeRenderers` | {'int': 2040} |
| `chromeTabs` | {'int': 2040} |
| `chromeTabsProbedProfiles` | {'int': 2040} |
| `chromeUtilityPssKb` | {'int': 2040} |
| `desktopPssKb` | {'int': 2040} |
| `hostPssKb` | {'int': 2040} |
| `kind` | {'str': 2040} |
| `memAvailableKb` | {'int': 2040} |
| `memTotalKb` | {'int': 2040} |
| `otherPssKb` | {'int': 2040} |
| `processes` | {'int': 2040} |
| `pssFallbackProcesses` | {'int': 2040} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
