# sandbox_telemetry_parse — 2026-12-06 13:39:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1789634 lines=3967
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3955 |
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
| `chromeBrowserPssKb` | {'int': 3955} |
| `chromeGpuPssKb` | {'int': 3955} |
| `chromeOtherPssKb` | {'int': 3955} |
| `chromeProcesses` | {'int': 3955} |
| `chromeProfiles` | {'int': 3955} |
| `chromeRendererMaxPssKb` | {'int': 3955} |
| `chromeRendererPssKb` | {'int': 3955} |
| `chromeRenderers` | {'int': 3955} |
| `chromeTabs` | {'int': 3955} |
| `chromeTabsProbedProfiles` | {'int': 3955} |
| `chromeUtilityPssKb` | {'int': 3955} |
| `desktopPssKb` | {'int': 3955} |
| `hostPssKb` | {'int': 3955} |
| `kind` | {'str': 3955} |
| `memAvailableKb` | {'int': 3955} |
| `memTotalKb` | {'int': 3955} |
| `otherPssKb` | {'int': 3955} |
| `processes` | {'int': 3955} |
| `pssFallbackProcesses` | {'int': 3955} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
