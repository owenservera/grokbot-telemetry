# sandbox_telemetry_parse — 2026-12-05 07:02:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1227016 lines=2723
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2711 |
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
| `chromeBrowserPssKb` | {'int': 2711} |
| `chromeGpuPssKb` | {'int': 2711} |
| `chromeOtherPssKb` | {'int': 2711} |
| `chromeProcesses` | {'int': 2711} |
| `chromeProfiles` | {'int': 2711} |
| `chromeRendererMaxPssKb` | {'int': 2711} |
| `chromeRendererPssKb` | {'int': 2711} |
| `chromeRenderers` | {'int': 2711} |
| `chromeTabs` | {'int': 2711} |
| `chromeTabsProbedProfiles` | {'int': 2711} |
| `chromeUtilityPssKb` | {'int': 2711} |
| `desktopPssKb` | {'int': 2711} |
| `hostPssKb` | {'int': 2711} |
| `kind` | {'str': 2711} |
| `memAvailableKb` | {'int': 2711} |
| `memTotalKb` | {'int': 2711} |
| `otherPssKb` | {'int': 2711} |
| `processes` | {'int': 2711} |
| `pssFallbackProcesses` | {'int': 2711} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
