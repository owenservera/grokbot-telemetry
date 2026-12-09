# sandbox_telemetry_parse — 2026-12-09 23:44:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3440976 lines=7619
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7603 |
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
| `chromeBrowserPssKb` | {'int': 7603} |
| `chromeGpuPssKb` | {'int': 7603} |
| `chromeOtherPssKb` | {'int': 7603} |
| `chromeProcesses` | {'int': 7603} |
| `chromeProfiles` | {'int': 7603} |
| `chromeRendererMaxPssKb` | {'int': 7603} |
| `chromeRendererPssKb` | {'int': 7603} |
| `chromeRenderers` | {'int': 7603} |
| `chromeTabs` | {'int': 7603} |
| `chromeTabsProbedProfiles` | {'int': 7603} |
| `chromeUtilityPssKb` | {'int': 7603} |
| `desktopPssKb` | {'int': 7603} |
| `hostPssKb` | {'int': 7603} |
| `kind` | {'str': 7603} |
| `memAvailableKb` | {'int': 7603} |
| `memTotalKb` | {'int': 7603} |
| `otherPssKb` | {'int': 7603} |
| `processes` | {'int': 7603} |
| `pssFallbackProcesses` | {'int': 7603} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
