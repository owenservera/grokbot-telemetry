# sandbox_telemetry_parse — 2026-12-10 06:05:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3576196 lines=7918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7902 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7902} |
| `chromeGpuPssKb` | {'int': 7902} |
| `chromeOtherPssKb` | {'int': 7902} |
| `chromeProcesses` | {'int': 7902} |
| `chromeProfiles` | {'int': 7902} |
| `chromeRendererMaxPssKb` | {'int': 7902} |
| `chromeRendererPssKb` | {'int': 7902} |
| `chromeRenderers` | {'int': 7902} |
| `chromeTabs` | {'int': 7902} |
| `chromeTabsProbedProfiles` | {'int': 7902} |
| `chromeUtilityPssKb` | {'int': 7902} |
| `desktopPssKb` | {'int': 7902} |
| `hostPssKb` | {'int': 7902} |
| `kind` | {'str': 7902} |
| `memAvailableKb` | {'int': 7902} |
| `memTotalKb` | {'int': 7902} |
| `otherPssKb` | {'int': 7902} |
| `processes` | {'int': 7902} |
| `pssFallbackProcesses` | {'int': 7902} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
