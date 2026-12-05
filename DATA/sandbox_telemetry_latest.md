# sandbox_telemetry_parse — 2026-12-05 13:31:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1337337 lines=2967
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2955 |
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
| `chromeBrowserPssKb` | {'int': 2955} |
| `chromeGpuPssKb` | {'int': 2955} |
| `chromeOtherPssKb` | {'int': 2955} |
| `chromeProcesses` | {'int': 2955} |
| `chromeProfiles` | {'int': 2955} |
| `chromeRendererMaxPssKb` | {'int': 2955} |
| `chromeRendererPssKb` | {'int': 2955} |
| `chromeRenderers` | {'int': 2955} |
| `chromeTabs` | {'int': 2955} |
| `chromeTabsProbedProfiles` | {'int': 2955} |
| `chromeUtilityPssKb` | {'int': 2955} |
| `desktopPssKb` | {'int': 2955} |
| `hostPssKb` | {'int': 2955} |
| `kind` | {'str': 2955} |
| `memAvailableKb` | {'int': 2955} |
| `memTotalKb` | {'int': 2955} |
| `otherPssKb` | {'int': 2955} |
| `processes` | {'int': 2955} |
| `pssFallbackProcesses` | {'int': 2955} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
