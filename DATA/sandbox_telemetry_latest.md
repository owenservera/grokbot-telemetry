# sandbox_telemetry_parse — 2026-12-10 13:29:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3726555 lines=8250
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8234 |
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
| `chromeBrowserPssKb` | {'int': 8234} |
| `chromeGpuPssKb` | {'int': 8234} |
| `chromeOtherPssKb` | {'int': 8234} |
| `chromeProcesses` | {'int': 8234} |
| `chromeProfiles` | {'int': 8234} |
| `chromeRendererMaxPssKb` | {'int': 8234} |
| `chromeRendererPssKb` | {'int': 8234} |
| `chromeRenderers` | {'int': 8234} |
| `chromeTabs` | {'int': 8234} |
| `chromeTabsProbedProfiles` | {'int': 8234} |
| `chromeUtilityPssKb` | {'int': 8234} |
| `desktopPssKb` | {'int': 8234} |
| `hostPssKb` | {'int': 8234} |
| `kind` | {'str': 8234} |
| `memAvailableKb` | {'int': 8234} |
| `memTotalKb` | {'int': 8234} |
| `otherPssKb` | {'int': 8234} |
| `processes` | {'int': 8234} |
| `pssFallbackProcesses` | {'int': 8234} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
