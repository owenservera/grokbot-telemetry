# sandbox_telemetry_parse — 2026-12-09 04:43:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3066157 lines=6789
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6775 |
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
| `chromeBrowserPssKb` | {'int': 6775} |
| `chromeGpuPssKb` | {'int': 6775} |
| `chromeOtherPssKb` | {'int': 6775} |
| `chromeProcesses` | {'int': 6775} |
| `chromeProfiles` | {'int': 6775} |
| `chromeRendererMaxPssKb` | {'int': 6775} |
| `chromeRendererPssKb` | {'int': 6775} |
| `chromeRenderers` | {'int': 6775} |
| `chromeTabs` | {'int': 6775} |
| `chromeTabsProbedProfiles` | {'int': 6775} |
| `chromeUtilityPssKb` | {'int': 6775} |
| `desktopPssKb` | {'int': 6775} |
| `hostPssKb` | {'int': 6775} |
| `kind` | {'str': 6775} |
| `memAvailableKb` | {'int': 6775} |
| `memTotalKb` | {'int': 6775} |
| `otherPssKb` | {'int': 6775} |
| `processes` | {'int': 6775} |
| `pssFallbackProcesses` | {'int': 6775} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
