# sandbox_telemetry_parse — 2026-12-10 04:05:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3532775 lines=7822
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7806 |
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
| `chromeBrowserPssKb` | {'int': 7806} |
| `chromeGpuPssKb` | {'int': 7806} |
| `chromeOtherPssKb` | {'int': 7806} |
| `chromeProcesses` | {'int': 7806} |
| `chromeProfiles` | {'int': 7806} |
| `chromeRendererMaxPssKb` | {'int': 7806} |
| `chromeRendererPssKb` | {'int': 7806} |
| `chromeRenderers` | {'int': 7806} |
| `chromeTabs` | {'int': 7806} |
| `chromeTabsProbedProfiles` | {'int': 7806} |
| `chromeUtilityPssKb` | {'int': 7806} |
| `desktopPssKb` | {'int': 7806} |
| `hostPssKb` | {'int': 7806} |
| `kind` | {'str': 7806} |
| `memAvailableKb` | {'int': 7806} |
| `memTotalKb` | {'int': 7806} |
| `otherPssKb` | {'int': 7806} |
| `processes` | {'int': 7806} |
| `pssFallbackProcesses` | {'int': 7806} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
