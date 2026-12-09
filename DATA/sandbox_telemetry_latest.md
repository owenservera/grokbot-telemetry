# sandbox_telemetry_parse — 2026-12-09 07:24:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3119519 lines=6907
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6893 |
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
| `chromeBrowserPssKb` | {'int': 6893} |
| `chromeGpuPssKb` | {'int': 6893} |
| `chromeOtherPssKb` | {'int': 6893} |
| `chromeProcesses` | {'int': 6893} |
| `chromeProfiles` | {'int': 6893} |
| `chromeRendererMaxPssKb` | {'int': 6893} |
| `chromeRendererPssKb` | {'int': 6893} |
| `chromeRenderers` | {'int': 6893} |
| `chromeTabs` | {'int': 6893} |
| `chromeTabsProbedProfiles` | {'int': 6893} |
| `chromeUtilityPssKb` | {'int': 6893} |
| `desktopPssKb` | {'int': 6893} |
| `hostPssKb` | {'int': 6893} |
| `kind` | {'str': 6893} |
| `memAvailableKb` | {'int': 6893} |
| `memTotalKb` | {'int': 6893} |
| `otherPssKb` | {'int': 6893} |
| `processes` | {'int': 6893} |
| `pssFallbackProcesses` | {'int': 6893} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
