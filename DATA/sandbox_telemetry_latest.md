# sandbox_telemetry_parse — 2026-12-05 05:51:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1207574 lines=2680
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2668 |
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
| `chromeBrowserPssKb` | {'int': 2668} |
| `chromeGpuPssKb` | {'int': 2668} |
| `chromeOtherPssKb` | {'int': 2668} |
| `chromeProcesses` | {'int': 2668} |
| `chromeProfiles` | {'int': 2668} |
| `chromeRendererMaxPssKb` | {'int': 2668} |
| `chromeRendererPssKb` | {'int': 2668} |
| `chromeRenderers` | {'int': 2668} |
| `chromeTabs` | {'int': 2668} |
| `chromeTabsProbedProfiles` | {'int': 2668} |
| `chromeUtilityPssKb` | {'int': 2668} |
| `desktopPssKb` | {'int': 2668} |
| `hostPssKb` | {'int': 2668} |
| `kind` | {'str': 2668} |
| `memAvailableKb` | {'int': 2668} |
| `memTotalKb` | {'int': 2668} |
| `otherPssKb` | {'int': 2668} |
| `processes` | {'int': 2668} |
| `pssFallbackProcesses` | {'int': 2668} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
