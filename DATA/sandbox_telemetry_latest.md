# sandbox_telemetry_parse — 2026-12-06 14:58:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1814051 lines=4021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4009 |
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
| `chromeBrowserPssKb` | {'int': 4009} |
| `chromeGpuPssKb` | {'int': 4009} |
| `chromeOtherPssKb` | {'int': 4009} |
| `chromeProcesses` | {'int': 4009} |
| `chromeProfiles` | {'int': 4009} |
| `chromeRendererMaxPssKb` | {'int': 4009} |
| `chromeRendererPssKb` | {'int': 4009} |
| `chromeRenderers` | {'int': 4009} |
| `chromeTabs` | {'int': 4009} |
| `chromeTabsProbedProfiles` | {'int': 4009} |
| `chromeUtilityPssKb` | {'int': 4009} |
| `desktopPssKb` | {'int': 4009} |
| `hostPssKb` | {'int': 4009} |
| `kind` | {'str': 4009} |
| `memAvailableKb` | {'int': 4009} |
| `memTotalKb` | {'int': 4009} |
| `otherPssKb` | {'int': 4009} |
| `processes` | {'int': 4009} |
| `pssFallbackProcesses` | {'int': 4009} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
