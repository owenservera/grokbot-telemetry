# sandbox_telemetry_parse — 2026-12-05 05:56:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1208930 lines=2683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2671 |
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
| `chromeBrowserPssKb` | {'int': 2671} |
| `chromeGpuPssKb` | {'int': 2671} |
| `chromeOtherPssKb` | {'int': 2671} |
| `chromeProcesses` | {'int': 2671} |
| `chromeProfiles` | {'int': 2671} |
| `chromeRendererMaxPssKb` | {'int': 2671} |
| `chromeRendererPssKb` | {'int': 2671} |
| `chromeRenderers` | {'int': 2671} |
| `chromeTabs` | {'int': 2671} |
| `chromeTabsProbedProfiles` | {'int': 2671} |
| `chromeUtilityPssKb` | {'int': 2671} |
| `desktopPssKb` | {'int': 2671} |
| `hostPssKb` | {'int': 2671} |
| `kind` | {'str': 2671} |
| `memAvailableKb` | {'int': 2671} |
| `memTotalKb` | {'int': 2671} |
| `otherPssKb` | {'int': 2671} |
| `processes` | {'int': 2671} |
| `pssFallbackProcesses` | {'int': 2671} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
