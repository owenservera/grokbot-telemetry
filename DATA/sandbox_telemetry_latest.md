# sandbox_telemetry_parse — 2026-12-10 04:28:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3539555 lines=7837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7821 |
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
| `chromeBrowserPssKb` | {'int': 7821} |
| `chromeGpuPssKb` | {'int': 7821} |
| `chromeOtherPssKb` | {'int': 7821} |
| `chromeProcesses` | {'int': 7821} |
| `chromeProfiles` | {'int': 7821} |
| `chromeRendererMaxPssKb` | {'int': 7821} |
| `chromeRendererPssKb` | {'int': 7821} |
| `chromeRenderers` | {'int': 7821} |
| `chromeTabs` | {'int': 7821} |
| `chromeTabsProbedProfiles` | {'int': 7821} |
| `chromeUtilityPssKb` | {'int': 7821} |
| `desktopPssKb` | {'int': 7821} |
| `hostPssKb` | {'int': 7821} |
| `kind` | {'str': 7821} |
| `memAvailableKb` | {'int': 7821} |
| `memTotalKb` | {'int': 7821} |
| `otherPssKb` | {'int': 7821} |
| `processes` | {'int': 7821} |
| `pssFallbackProcesses` | {'int': 7821} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
