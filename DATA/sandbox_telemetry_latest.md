# sandbox_telemetry_parse — 2026-12-05 02:45:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1157380 lines=2569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2557 |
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
| `chromeBrowserPssKb` | {'int': 2557} |
| `chromeGpuPssKb` | {'int': 2557} |
| `chromeOtherPssKb` | {'int': 2557} |
| `chromeProcesses` | {'int': 2557} |
| `chromeProfiles` | {'int': 2557} |
| `chromeRendererMaxPssKb` | {'int': 2557} |
| `chromeRendererPssKb` | {'int': 2557} |
| `chromeRenderers` | {'int': 2557} |
| `chromeTabs` | {'int': 2557} |
| `chromeTabsProbedProfiles` | {'int': 2557} |
| `chromeUtilityPssKb` | {'int': 2557} |
| `desktopPssKb` | {'int': 2557} |
| `hostPssKb` | {'int': 2557} |
| `kind` | {'str': 2557} |
| `memAvailableKb` | {'int': 2557} |
| `memTotalKb` | {'int': 2557} |
| `otherPssKb` | {'int': 2557} |
| `processes` | {'int': 2557} |
| `pssFallbackProcesses` | {'int': 2557} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
