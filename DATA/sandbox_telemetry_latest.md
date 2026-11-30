# sandbox_telemetry_parse — 2026-11-30 18:43:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1985667 lines=4395
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4387 |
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
| `chromeBrowserPssKb` | {'int': 4387} |
| `chromeGpuPssKb` | {'int': 4387} |
| `chromeOtherPssKb` | {'int': 4387} |
| `chromeProcesses` | {'int': 4387} |
| `chromeProfiles` | {'int': 4387} |
| `chromeRendererMaxPssKb` | {'int': 4387} |
| `chromeRendererPssKb` | {'int': 4387} |
| `chromeRenderers` | {'int': 4387} |
| `chromeTabs` | {'int': 4387} |
| `chromeTabsProbedProfiles` | {'int': 4387} |
| `chromeUtilityPssKb` | {'int': 4387} |
| `desktopPssKb` | {'int': 4387} |
| `hostPssKb` | {'int': 4387} |
| `kind` | {'str': 4387} |
| `memAvailableKb` | {'int': 4387} |
| `memTotalKb` | {'int': 4387} |
| `otherPssKb` | {'int': 4387} |
| `processes` | {'int': 4387} |
| `pssFallbackProcesses` | {'int': 4387} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
