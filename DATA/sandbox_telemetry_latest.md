# sandbox_telemetry_parse — 2026-12-10 20:29:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3871175 lines=8571
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8553 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8553} |
| `chromeGpuPssKb` | {'int': 8553} |
| `chromeOtherPssKb` | {'int': 8553} |
| `chromeProcesses` | {'int': 8553} |
| `chromeProfiles` | {'int': 8553} |
| `chromeRendererMaxPssKb` | {'int': 8553} |
| `chromeRendererPssKb` | {'int': 8553} |
| `chromeRenderers` | {'int': 8553} |
| `chromeTabs` | {'int': 8553} |
| `chromeTabsProbedProfiles` | {'int': 8553} |
| `chromeUtilityPssKb` | {'int': 8553} |
| `desktopPssKb` | {'int': 8553} |
| `hostPssKb` | {'int': 8553} |
| `kind` | {'str': 8553} |
| `memAvailableKb` | {'int': 8553} |
| `memTotalKb` | {'int': 8553} |
| `otherPssKb` | {'int': 8553} |
| `processes` | {'int': 8553} |
| `pssFallbackProcesses` | {'int': 8553} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
