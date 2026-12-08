# sandbox_telemetry_parse — 2026-12-08 08:46:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2676060 lines=5925
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5913 |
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
| `chromeBrowserPssKb` | {'int': 5913} |
| `chromeGpuPssKb` | {'int': 5913} |
| `chromeOtherPssKb` | {'int': 5913} |
| `chromeProcesses` | {'int': 5913} |
| `chromeProfiles` | {'int': 5913} |
| `chromeRendererMaxPssKb` | {'int': 5913} |
| `chromeRendererPssKb` | {'int': 5913} |
| `chromeRenderers` | {'int': 5913} |
| `chromeTabs` | {'int': 5913} |
| `chromeTabsProbedProfiles` | {'int': 5913} |
| `chromeUtilityPssKb` | {'int': 5913} |
| `desktopPssKb` | {'int': 5913} |
| `hostPssKb` | {'int': 5913} |
| `kind` | {'str': 5913} |
| `memAvailableKb` | {'int': 5913} |
| `memTotalKb` | {'int': 5913} |
| `otherPssKb` | {'int': 5913} |
| `processes` | {'int': 5913} |
| `pssFallbackProcesses` | {'int': 5913} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
