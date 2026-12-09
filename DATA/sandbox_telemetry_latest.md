# sandbox_telemetry_parse — 2026-12-09 21:41:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3402527 lines=7534
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7518 |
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
| `chromeBrowserPssKb` | {'int': 7518} |
| `chromeGpuPssKb` | {'int': 7518} |
| `chromeOtherPssKb` | {'int': 7518} |
| `chromeProcesses` | {'int': 7518} |
| `chromeProfiles` | {'int': 7518} |
| `chromeRendererMaxPssKb` | {'int': 7518} |
| `chromeRendererPssKb` | {'int': 7518} |
| `chromeRenderers` | {'int': 7518} |
| `chromeTabs` | {'int': 7518} |
| `chromeTabsProbedProfiles` | {'int': 7518} |
| `chromeUtilityPssKb` | {'int': 7518} |
| `desktopPssKb` | {'int': 7518} |
| `hostPssKb` | {'int': 7518} |
| `kind` | {'str': 7518} |
| `memAvailableKb` | {'int': 7518} |
| `memTotalKb` | {'int': 7518} |
| `otherPssKb` | {'int': 7518} |
| `processes` | {'int': 7518} |
| `pssFallbackProcesses` | {'int': 7518} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
