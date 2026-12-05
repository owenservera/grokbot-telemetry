# sandbox_telemetry_parse — 2026-12-05 17:10:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1405183 lines=3117
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3105 |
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
| `chromeBrowserPssKb` | {'int': 3105} |
| `chromeGpuPssKb` | {'int': 3105} |
| `chromeOtherPssKb` | {'int': 3105} |
| `chromeProcesses` | {'int': 3105} |
| `chromeProfiles` | {'int': 3105} |
| `chromeRendererMaxPssKb` | {'int': 3105} |
| `chromeRendererPssKb` | {'int': 3105} |
| `chromeRenderers` | {'int': 3105} |
| `chromeTabs` | {'int': 3105} |
| `chromeTabsProbedProfiles` | {'int': 3105} |
| `chromeUtilityPssKb` | {'int': 3105} |
| `desktopPssKb` | {'int': 3105} |
| `hostPssKb` | {'int': 3105} |
| `kind` | {'str': 3105} |
| `memAvailableKb` | {'int': 3105} |
| `memTotalKb` | {'int': 3105} |
| `otherPssKb` | {'int': 3105} |
| `processes` | {'int': 3105} |
| `pssFallbackProcesses` | {'int': 3105} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
