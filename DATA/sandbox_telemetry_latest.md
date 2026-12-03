# sandbox_telemetry_parse — 2026-12-03 10:21:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=374378 lines=836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 826 |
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
| `chromeBrowserPssKb` | {'int': 826} |
| `chromeGpuPssKb` | {'int': 826} |
| `chromeOtherPssKb` | {'int': 826} |
| `chromeProcesses` | {'int': 826} |
| `chromeProfiles` | {'int': 826} |
| `chromeRendererMaxPssKb` | {'int': 826} |
| `chromeRendererPssKb` | {'int': 826} |
| `chromeRenderers` | {'int': 826} |
| `chromeTabs` | {'int': 826} |
| `chromeTabsProbedProfiles` | {'int': 826} |
| `chromeUtilityPssKb` | {'int': 826} |
| `desktopPssKb` | {'int': 826} |
| `hostPssKb` | {'int': 826} |
| `kind` | {'str': 826} |
| `memAvailableKb` | {'int': 826} |
| `memTotalKb` | {'int': 826} |
| `otherPssKb` | {'int': 826} |
| `processes` | {'int': 826} |
| `pssFallbackProcesses` | {'int': 826} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
