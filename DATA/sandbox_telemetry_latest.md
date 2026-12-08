# sandbox_telemetry_parse — 2026-12-08 01:24:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2515390 lines=5570
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5558 |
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
| `chromeBrowserPssKb` | {'int': 5558} |
| `chromeGpuPssKb` | {'int': 5558} |
| `chromeOtherPssKb` | {'int': 5558} |
| `chromeProcesses` | {'int': 5558} |
| `chromeProfiles` | {'int': 5558} |
| `chromeRendererMaxPssKb` | {'int': 5558} |
| `chromeRendererPssKb` | {'int': 5558} |
| `chromeRenderers` | {'int': 5558} |
| `chromeTabs` | {'int': 5558} |
| `chromeTabsProbedProfiles` | {'int': 5558} |
| `chromeUtilityPssKb` | {'int': 5558} |
| `desktopPssKb` | {'int': 5558} |
| `hostPssKb` | {'int': 5558} |
| `kind` | {'str': 5558} |
| `memAvailableKb` | {'int': 5558} |
| `memTotalKb` | {'int': 5558} |
| `otherPssKb` | {'int': 5558} |
| `processes` | {'int': 5558} |
| `pssFallbackProcesses` | {'int': 5558} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
