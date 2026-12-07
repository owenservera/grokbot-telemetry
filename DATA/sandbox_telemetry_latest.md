# sandbox_telemetry_parse — 2026-12-07 20:08:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2407616 lines=5332
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5320 |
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
| `chromeBrowserPssKb` | {'int': 5320} |
| `chromeGpuPssKb` | {'int': 5320} |
| `chromeOtherPssKb` | {'int': 5320} |
| `chromeProcesses` | {'int': 5320} |
| `chromeProfiles` | {'int': 5320} |
| `chromeRendererMaxPssKb` | {'int': 5320} |
| `chromeRendererPssKb` | {'int': 5320} |
| `chromeRenderers` | {'int': 5320} |
| `chromeTabs` | {'int': 5320} |
| `chromeTabsProbedProfiles` | {'int': 5320} |
| `chromeUtilityPssKb` | {'int': 5320} |
| `desktopPssKb` | {'int': 5320} |
| `hostPssKb` | {'int': 5320} |
| `kind` | {'str': 5320} |
| `memAvailableKb` | {'int': 5320} |
| `memTotalKb` | {'int': 5320} |
| `otherPssKb` | {'int': 5320} |
| `processes` | {'int': 5320} |
| `pssFallbackProcesses` | {'int': 5320} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
