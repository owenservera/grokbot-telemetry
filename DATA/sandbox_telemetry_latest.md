# sandbox_telemetry_parse — 2026-12-05 04:15:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1184066 lines=2628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2616 |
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
| `chromeBrowserPssKb` | {'int': 2616} |
| `chromeGpuPssKb` | {'int': 2616} |
| `chromeOtherPssKb` | {'int': 2616} |
| `chromeProcesses` | {'int': 2616} |
| `chromeProfiles` | {'int': 2616} |
| `chromeRendererMaxPssKb` | {'int': 2616} |
| `chromeRendererPssKb` | {'int': 2616} |
| `chromeRenderers` | {'int': 2616} |
| `chromeTabs` | {'int': 2616} |
| `chromeTabsProbedProfiles` | {'int': 2616} |
| `chromeUtilityPssKb` | {'int': 2616} |
| `desktopPssKb` | {'int': 2616} |
| `hostPssKb` | {'int': 2616} |
| `kind` | {'str': 2616} |
| `memAvailableKb` | {'int': 2616} |
| `memTotalKb` | {'int': 2616} |
| `otherPssKb` | {'int': 2616} |
| `processes` | {'int': 2616} |
| `pssFallbackProcesses` | {'int': 2616} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
