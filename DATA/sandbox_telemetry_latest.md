# sandbox_telemetry_parse — 2026-12-06 10:46:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1735786 lines=3848
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3836 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3836} |
| `chromeGpuPssKb` | {'int': 3836} |
| `chromeOtherPssKb` | {'int': 3836} |
| `chromeProcesses` | {'int': 3836} |
| `chromeProfiles` | {'int': 3836} |
| `chromeRendererMaxPssKb` | {'int': 3836} |
| `chromeRendererPssKb` | {'int': 3836} |
| `chromeRenderers` | {'int': 3836} |
| `chromeTabs` | {'int': 3836} |
| `chromeTabsProbedProfiles` | {'int': 3836} |
| `chromeUtilityPssKb` | {'int': 3836} |
| `desktopPssKb` | {'int': 3836} |
| `hostPssKb` | {'int': 3836} |
| `kind` | {'str': 3836} |
| `memAvailableKb` | {'int': 3836} |
| `memTotalKb` | {'int': 3836} |
| `otherPssKb` | {'int': 3836} |
| `processes` | {'int': 3836} |
| `pssFallbackProcesses` | {'int': 3836} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
