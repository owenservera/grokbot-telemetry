# sandbox_telemetry_parse — 2026-12-08 05:18:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2601870 lines=5761
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5749 |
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
| `chromeBrowserPssKb` | {'int': 5749} |
| `chromeGpuPssKb` | {'int': 5749} |
| `chromeOtherPssKb` | {'int': 5749} |
| `chromeProcesses` | {'int': 5749} |
| `chromeProfiles` | {'int': 5749} |
| `chromeRendererMaxPssKb` | {'int': 5749} |
| `chromeRendererPssKb` | {'int': 5749} |
| `chromeRenderers` | {'int': 5749} |
| `chromeTabs` | {'int': 5749} |
| `chromeTabsProbedProfiles` | {'int': 5749} |
| `chromeUtilityPssKb` | {'int': 5749} |
| `desktopPssKb` | {'int': 5749} |
| `hostPssKb` | {'int': 5749} |
| `kind` | {'str': 5749} |
| `memAvailableKb` | {'int': 5749} |
| `memTotalKb` | {'int': 5749} |
| `otherPssKb` | {'int': 5749} |
| `processes` | {'int': 5749} |
| `pssFallbackProcesses` | {'int': 5749} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
