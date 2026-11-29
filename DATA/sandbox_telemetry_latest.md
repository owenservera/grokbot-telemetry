# sandbox_telemetry_parse — 2026-11-29 07:03:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1270728 lines=2815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2807 |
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
| `chromeBrowserPssKb` | {'int': 2807} |
| `chromeGpuPssKb` | {'int': 2807} |
| `chromeOtherPssKb` | {'int': 2807} |
| `chromeProcesses` | {'int': 2807} |
| `chromeProfiles` | {'int': 2807} |
| `chromeRendererMaxPssKb` | {'int': 2807} |
| `chromeRendererPssKb` | {'int': 2807} |
| `chromeRenderers` | {'int': 2807} |
| `chromeTabs` | {'int': 2807} |
| `chromeTabsProbedProfiles` | {'int': 2807} |
| `chromeUtilityPssKb` | {'int': 2807} |
| `desktopPssKb` | {'int': 2807} |
| `hostPssKb` | {'int': 2807} |
| `kind` | {'str': 2807} |
| `memAvailableKb` | {'int': 2807} |
| `memTotalKb` | {'int': 2807} |
| `otherPssKb` | {'int': 2807} |
| `processes` | {'int': 2807} |
| `pssFallbackProcesses` | {'int': 2807} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
