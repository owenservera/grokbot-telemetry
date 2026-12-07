# sandbox_telemetry_parse — 2026-12-07 12:45:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2259980 lines=5006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4994 |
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
| `chromeBrowserPssKb` | {'int': 4994} |
| `chromeGpuPssKb` | {'int': 4994} |
| `chromeOtherPssKb` | {'int': 4994} |
| `chromeProcesses` | {'int': 4994} |
| `chromeProfiles` | {'int': 4994} |
| `chromeRendererMaxPssKb` | {'int': 4994} |
| `chromeRendererPssKb` | {'int': 4994} |
| `chromeRenderers` | {'int': 4994} |
| `chromeTabs` | {'int': 4994} |
| `chromeTabsProbedProfiles` | {'int': 4994} |
| `chromeUtilityPssKb` | {'int': 4994} |
| `desktopPssKb` | {'int': 4994} |
| `hostPssKb` | {'int': 4994} |
| `kind` | {'str': 4994} |
| `memAvailableKb` | {'int': 4994} |
| `memTotalKb` | {'int': 4994} |
| `otherPssKb` | {'int': 4994} |
| `processes` | {'int': 4994} |
| `pssFallbackProcesses` | {'int': 4994} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
