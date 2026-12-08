# sandbox_telemetry_parse — 2026-12-08 20:53:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2913743 lines=6452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6438 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6438} |
| `chromeGpuPssKb` | {'int': 6438} |
| `chromeOtherPssKb` | {'int': 6438} |
| `chromeProcesses` | {'int': 6438} |
| `chromeProfiles` | {'int': 6438} |
| `chromeRendererMaxPssKb` | {'int': 6438} |
| `chromeRendererPssKb` | {'int': 6438} |
| `chromeRenderers` | {'int': 6438} |
| `chromeTabs` | {'int': 6438} |
| `chromeTabsProbedProfiles` | {'int': 6438} |
| `chromeUtilityPssKb` | {'int': 6438} |
| `desktopPssKb` | {'int': 6438} |
| `hostPssKb` | {'int': 6438} |
| `kind` | {'str': 6438} |
| `memAvailableKb` | {'int': 6438} |
| `memTotalKb` | {'int': 6438} |
| `otherPssKb` | {'int': 6438} |
| `processes` | {'int': 6438} |
| `pssFallbackProcesses` | {'int': 6438} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
