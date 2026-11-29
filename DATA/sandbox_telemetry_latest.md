# sandbox_telemetry_parse — 2026-11-29 03:28:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1192905 lines=2643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2635 |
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
| `chromeBrowserPssKb` | {'int': 2635} |
| `chromeGpuPssKb` | {'int': 2635} |
| `chromeOtherPssKb` | {'int': 2635} |
| `chromeProcesses` | {'int': 2635} |
| `chromeProfiles` | {'int': 2635} |
| `chromeRendererMaxPssKb` | {'int': 2635} |
| `chromeRendererPssKb` | {'int': 2635} |
| `chromeRenderers` | {'int': 2635} |
| `chromeTabs` | {'int': 2635} |
| `chromeTabsProbedProfiles` | {'int': 2635} |
| `chromeUtilityPssKb` | {'int': 2635} |
| `desktopPssKb` | {'int': 2635} |
| `hostPssKb` | {'int': 2635} |
| `kind` | {'str': 2635} |
| `memAvailableKb` | {'int': 2635} |
| `memTotalKb` | {'int': 2635} |
| `otherPssKb` | {'int': 2635} |
| `processes` | {'int': 2635} |
| `pssFallbackProcesses` | {'int': 2635} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
