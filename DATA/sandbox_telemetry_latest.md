# sandbox_telemetry_parse — 2026-12-07 06:36:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2123640 lines=4705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4693 |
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
| `chromeBrowserPssKb` | {'int': 4693} |
| `chromeGpuPssKb` | {'int': 4693} |
| `chromeOtherPssKb` | {'int': 4693} |
| `chromeProcesses` | {'int': 4693} |
| `chromeProfiles` | {'int': 4693} |
| `chromeRendererMaxPssKb` | {'int': 4693} |
| `chromeRendererPssKb` | {'int': 4693} |
| `chromeRenderers` | {'int': 4693} |
| `chromeTabs` | {'int': 4693} |
| `chromeTabsProbedProfiles` | {'int': 4693} |
| `chromeUtilityPssKb` | {'int': 4693} |
| `desktopPssKb` | {'int': 4693} |
| `hostPssKb` | {'int': 4693} |
| `kind` | {'str': 4693} |
| `memAvailableKb` | {'int': 4693} |
| `memTotalKb` | {'int': 4693} |
| `otherPssKb` | {'int': 4693} |
| `processes` | {'int': 4693} |
| `pssFallbackProcesses` | {'int': 4693} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
