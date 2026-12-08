# sandbox_telemetry_parse — 2026-12-08 14:02:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2782816 lines=6161
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6149 |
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
| `chromeBrowserPssKb` | {'int': 6149} |
| `chromeGpuPssKb` | {'int': 6149} |
| `chromeOtherPssKb` | {'int': 6149} |
| `chromeProcesses` | {'int': 6149} |
| `chromeProfiles` | {'int': 6149} |
| `chromeRendererMaxPssKb` | {'int': 6149} |
| `chromeRendererPssKb` | {'int': 6149} |
| `chromeRenderers` | {'int': 6149} |
| `chromeTabs` | {'int': 6149} |
| `chromeTabsProbedProfiles` | {'int': 6149} |
| `chromeUtilityPssKb` | {'int': 6149} |
| `desktopPssKb` | {'int': 6149} |
| `hostPssKb` | {'int': 6149} |
| `kind` | {'str': 6149} |
| `memAvailableKb` | {'int': 6149} |
| `memTotalKb` | {'int': 6149} |
| `otherPssKb` | {'int': 6149} |
| `processes` | {'int': 6149} |
| `pssFallbackProcesses` | {'int': 6149} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
