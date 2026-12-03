# sandbox_telemetry_parse — 2026-12-03 09:41:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=363530 lines=812
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 802 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 802} |
| `chromeGpuPssKb` | {'int': 802} |
| `chromeOtherPssKb` | {'int': 802} |
| `chromeProcesses` | {'int': 802} |
| `chromeProfiles` | {'int': 802} |
| `chromeRendererMaxPssKb` | {'int': 802} |
| `chromeRendererPssKb` | {'int': 802} |
| `chromeRenderers` | {'int': 802} |
| `chromeTabs` | {'int': 802} |
| `chromeTabsProbedProfiles` | {'int': 802} |
| `chromeUtilityPssKb` | {'int': 802} |
| `desktopPssKb` | {'int': 802} |
| `hostPssKb` | {'int': 802} |
| `kind` | {'str': 802} |
| `memAvailableKb` | {'int': 802} |
| `memTotalKb` | {'int': 802} |
| `otherPssKb` | {'int': 802} |
| `processes` | {'int': 802} |
| `pssFallbackProcesses` | {'int': 802} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
