# sandbox_telemetry_parse — 2026-11-29 14:31:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1430410 lines=3168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3160 |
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
| `chromeBrowserPssKb` | {'int': 3160} |
| `chromeGpuPssKb` | {'int': 3160} |
| `chromeOtherPssKb` | {'int': 3160} |
| `chromeProcesses` | {'int': 3160} |
| `chromeProfiles` | {'int': 3160} |
| `chromeRendererMaxPssKb` | {'int': 3160} |
| `chromeRendererPssKb` | {'int': 3160} |
| `chromeRenderers` | {'int': 3160} |
| `chromeTabs` | {'int': 3160} |
| `chromeTabsProbedProfiles` | {'int': 3160} |
| `chromeUtilityPssKb` | {'int': 3160} |
| `desktopPssKb` | {'int': 3160} |
| `hostPssKb` | {'int': 3160} |
| `kind` | {'str': 3160} |
| `memAvailableKb` | {'int': 3160} |
| `memTotalKb` | {'int': 3160} |
| `otherPssKb` | {'int': 3160} |
| `processes` | {'int': 3160} |
| `pssFallbackProcesses` | {'int': 3160} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
