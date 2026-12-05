# sandbox_telemetry_parse — 2026-12-05 05:12:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1197176 lines=2657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2645 |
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
| `chromeBrowserPssKb` | {'int': 2645} |
| `chromeGpuPssKb` | {'int': 2645} |
| `chromeOtherPssKb` | {'int': 2645} |
| `chromeProcesses` | {'int': 2645} |
| `chromeProfiles` | {'int': 2645} |
| `chromeRendererMaxPssKb` | {'int': 2645} |
| `chromeRendererPssKb` | {'int': 2645} |
| `chromeRenderers` | {'int': 2645} |
| `chromeTabs` | {'int': 2645} |
| `chromeTabsProbedProfiles` | {'int': 2645} |
| `chromeUtilityPssKb` | {'int': 2645} |
| `desktopPssKb` | {'int': 2645} |
| `hostPssKb` | {'int': 2645} |
| `kind` | {'str': 2645} |
| `memAvailableKb` | {'int': 2645} |
| `memTotalKb` | {'int': 2645} |
| `otherPssKb` | {'int': 2645} |
| `processes` | {'int': 2645} |
| `pssFallbackProcesses` | {'int': 2645} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
