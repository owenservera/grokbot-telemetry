# sandbox_telemetry_parse — 2026-12-07 07:57:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2150820 lines=4765
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4753 |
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
| `chromeBrowserPssKb` | {'int': 4753} |
| `chromeGpuPssKb` | {'int': 4753} |
| `chromeOtherPssKb` | {'int': 4753} |
| `chromeProcesses` | {'int': 4753} |
| `chromeProfiles` | {'int': 4753} |
| `chromeRendererMaxPssKb` | {'int': 4753} |
| `chromeRendererPssKb` | {'int': 4753} |
| `chromeRenderers` | {'int': 4753} |
| `chromeTabs` | {'int': 4753} |
| `chromeTabsProbedProfiles` | {'int': 4753} |
| `chromeUtilityPssKb` | {'int': 4753} |
| `desktopPssKb` | {'int': 4753} |
| `hostPssKb` | {'int': 4753} |
| `kind` | {'str': 4753} |
| `memAvailableKb` | {'int': 4753} |
| `memTotalKb` | {'int': 4753} |
| `otherPssKb` | {'int': 4753} |
| `processes` | {'int': 4753} |
| `pssFallbackProcesses` | {'int': 4753} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
