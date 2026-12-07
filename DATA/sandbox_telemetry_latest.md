# sandbox_telemetry_parse — 2026-12-08 00:18:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2489127 lines=5512
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5500 |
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
| `chromeBrowserPssKb` | {'int': 5500} |
| `chromeGpuPssKb` | {'int': 5500} |
| `chromeOtherPssKb` | {'int': 5500} |
| `chromeProcesses` | {'int': 5500} |
| `chromeProfiles` | {'int': 5500} |
| `chromeRendererMaxPssKb` | {'int': 5500} |
| `chromeRendererPssKb` | {'int': 5500} |
| `chromeRenderers` | {'int': 5500} |
| `chromeTabs` | {'int': 5500} |
| `chromeTabsProbedProfiles` | {'int': 5500} |
| `chromeUtilityPssKb` | {'int': 5500} |
| `desktopPssKb` | {'int': 5500} |
| `hostPssKb` | {'int': 5500} |
| `kind` | {'str': 5500} |
| `memAvailableKb` | {'int': 5500} |
| `memTotalKb` | {'int': 5500} |
| `otherPssKb` | {'int': 5500} |
| `processes` | {'int': 5500} |
| `pssFallbackProcesses` | {'int': 5500} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
