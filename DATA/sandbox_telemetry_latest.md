# sandbox_telemetry_parse — 2026-12-10 08:21:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3624650 lines=8025
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8009 |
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
| `chromeBrowserPssKb` | {'int': 8009} |
| `chromeGpuPssKb` | {'int': 8009} |
| `chromeOtherPssKb` | {'int': 8009} |
| `chromeProcesses` | {'int': 8009} |
| `chromeProfiles` | {'int': 8009} |
| `chromeRendererMaxPssKb` | {'int': 8009} |
| `chromeRendererPssKb` | {'int': 8009} |
| `chromeRenderers` | {'int': 8009} |
| `chromeTabs` | {'int': 8009} |
| `chromeTabsProbedProfiles` | {'int': 8009} |
| `chromeUtilityPssKb` | {'int': 8009} |
| `desktopPssKb` | {'int': 8009} |
| `hostPssKb` | {'int': 8009} |
| `kind` | {'str': 8009} |
| `memAvailableKb` | {'int': 8009} |
| `memTotalKb` | {'int': 8009} |
| `otherPssKb` | {'int': 8009} |
| `processes` | {'int': 8009} |
| `pssFallbackProcesses` | {'int': 8009} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
