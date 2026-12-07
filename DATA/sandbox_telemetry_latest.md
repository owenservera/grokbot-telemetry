# sandbox_telemetry_parse — 2026-12-07 09:13:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2179812 lines=4829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4817 |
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
| `chromeBrowserPssKb` | {'int': 4817} |
| `chromeGpuPssKb` | {'int': 4817} |
| `chromeOtherPssKb` | {'int': 4817} |
| `chromeProcesses` | {'int': 4817} |
| `chromeProfiles` | {'int': 4817} |
| `chromeRendererMaxPssKb` | {'int': 4817} |
| `chromeRendererPssKb` | {'int': 4817} |
| `chromeRenderers` | {'int': 4817} |
| `chromeTabs` | {'int': 4817} |
| `chromeTabsProbedProfiles` | {'int': 4817} |
| `chromeUtilityPssKb` | {'int': 4817} |
| `desktopPssKb` | {'int': 4817} |
| `hostPssKb` | {'int': 4817} |
| `kind` | {'str': 4817} |
| `memAvailableKb` | {'int': 4817} |
| `memTotalKb` | {'int': 4817} |
| `otherPssKb` | {'int': 4817} |
| `processes` | {'int': 4817} |
| `pssFallbackProcesses` | {'int': 4817} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
