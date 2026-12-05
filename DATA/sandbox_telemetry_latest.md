# sandbox_telemetry_parse — 2026-12-05 06:42:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1220687 lines=2709
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2697 |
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
| `chromeBrowserPssKb` | {'int': 2697} |
| `chromeGpuPssKb` | {'int': 2697} |
| `chromeOtherPssKb` | {'int': 2697} |
| `chromeProcesses` | {'int': 2697} |
| `chromeProfiles` | {'int': 2697} |
| `chromeRendererMaxPssKb` | {'int': 2697} |
| `chromeRendererPssKb` | {'int': 2697} |
| `chromeRenderers` | {'int': 2697} |
| `chromeTabs` | {'int': 2697} |
| `chromeTabsProbedProfiles` | {'int': 2697} |
| `chromeUtilityPssKb` | {'int': 2697} |
| `desktopPssKb` | {'int': 2697} |
| `hostPssKb` | {'int': 2697} |
| `kind` | {'str': 2697} |
| `memAvailableKb` | {'int': 2697} |
| `memTotalKb` | {'int': 2697} |
| `otherPssKb` | {'int': 2697} |
| `processes` | {'int': 2697} |
| `pssFallbackProcesses` | {'int': 2697} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
