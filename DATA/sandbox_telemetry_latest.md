# sandbox_telemetry_parse — 2026-11-30 23:38:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2072021 lines=4586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4578 |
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
| `chromeBrowserPssKb` | {'int': 4578} |
| `chromeGpuPssKb` | {'int': 4578} |
| `chromeOtherPssKb` | {'int': 4578} |
| `chromeProcesses` | {'int': 4578} |
| `chromeProfiles` | {'int': 4578} |
| `chromeRendererMaxPssKb` | {'int': 4578} |
| `chromeRendererPssKb` | {'int': 4578} |
| `chromeRenderers` | {'int': 4578} |
| `chromeTabs` | {'int': 4578} |
| `chromeTabsProbedProfiles` | {'int': 4578} |
| `chromeUtilityPssKb` | {'int': 4578} |
| `desktopPssKb` | {'int': 4578} |
| `hostPssKb` | {'int': 4578} |
| `kind` | {'str': 4578} |
| `memAvailableKb` | {'int': 4578} |
| `memTotalKb` | {'int': 4578} |
| `otherPssKb` | {'int': 4578} |
| `processes` | {'int': 4578} |
| `pssFallbackProcesses` | {'int': 4578} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
