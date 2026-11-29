# sandbox_telemetry_parse — 2026-11-29 07:05:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1271634 lines=2817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2809 |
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
| `chromeBrowserPssKb` | {'int': 2809} |
| `chromeGpuPssKb` | {'int': 2809} |
| `chromeOtherPssKb` | {'int': 2809} |
| `chromeProcesses` | {'int': 2809} |
| `chromeProfiles` | {'int': 2809} |
| `chromeRendererMaxPssKb` | {'int': 2809} |
| `chromeRendererPssKb` | {'int': 2809} |
| `chromeRenderers` | {'int': 2809} |
| `chromeTabs` | {'int': 2809} |
| `chromeTabsProbedProfiles` | {'int': 2809} |
| `chromeUtilityPssKb` | {'int': 2809} |
| `desktopPssKb` | {'int': 2809} |
| `hostPssKb` | {'int': 2809} |
| `kind` | {'str': 2809} |
| `memAvailableKb` | {'int': 2809} |
| `memTotalKb` | {'int': 2809} |
| `otherPssKb` | {'int': 2809} |
| `processes` | {'int': 2809} |
| `pssFallbackProcesses` | {'int': 2809} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
