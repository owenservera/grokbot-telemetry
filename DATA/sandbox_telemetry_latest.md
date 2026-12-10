# sandbox_telemetry_parse — 2026-12-10 16:38:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3792829 lines=8398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8380 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8380} |
| `chromeGpuPssKb` | {'int': 8380} |
| `chromeOtherPssKb` | {'int': 8380} |
| `chromeProcesses` | {'int': 8380} |
| `chromeProfiles` | {'int': 8380} |
| `chromeRendererMaxPssKb` | {'int': 8380} |
| `chromeRendererPssKb` | {'int': 8380} |
| `chromeRenderers` | {'int': 8380} |
| `chromeTabs` | {'int': 8380} |
| `chromeTabsProbedProfiles` | {'int': 8380} |
| `chromeUtilityPssKb` | {'int': 8380} |
| `desktopPssKb` | {'int': 8380} |
| `hostPssKb` | {'int': 8380} |
| `kind` | {'str': 8380} |
| `memAvailableKb` | {'int': 8380} |
| `memTotalKb` | {'int': 8380} |
| `otherPssKb` | {'int': 8380} |
| `processes` | {'int': 8380} |
| `pssFallbackProcesses` | {'int': 8380} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
