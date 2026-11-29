# sandbox_telemetry_parse — 2026-11-29 11:02:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1357582 lines=3007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2999 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2999} |
| `chromeGpuPssKb` | {'int': 2999} |
| `chromeOtherPssKb` | {'int': 2999} |
| `chromeProcesses` | {'int': 2999} |
| `chromeProfiles` | {'int': 2999} |
| `chromeRendererMaxPssKb` | {'int': 2999} |
| `chromeRendererPssKb` | {'int': 2999} |
| `chromeRenderers` | {'int': 2999} |
| `chromeTabs` | {'int': 2999} |
| `chromeTabsProbedProfiles` | {'int': 2999} |
| `chromeUtilityPssKb` | {'int': 2999} |
| `desktopPssKb` | {'int': 2999} |
| `hostPssKb` | {'int': 2999} |
| `kind` | {'str': 2999} |
| `memAvailableKb` | {'int': 2999} |
| `memTotalKb` | {'int': 2999} |
| `otherPssKb` | {'int': 2999} |
| `processes` | {'int': 2999} |
| `pssFallbackProcesses` | {'int': 2999} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
