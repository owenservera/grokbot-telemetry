# sandbox_telemetry_parse — 2026-11-29 06:34:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1261679 lines=2795
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2787 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2787} |
| `chromeGpuPssKb` | {'int': 2787} |
| `chromeOtherPssKb` | {'int': 2787} |
| `chromeProcesses` | {'int': 2787} |
| `chromeProfiles` | {'int': 2787} |
| `chromeRendererMaxPssKb` | {'int': 2787} |
| `chromeRendererPssKb` | {'int': 2787} |
| `chromeRenderers` | {'int': 2787} |
| `chromeTabs` | {'int': 2787} |
| `chromeTabsProbedProfiles` | {'int': 2787} |
| `chromeUtilityPssKb` | {'int': 2787} |
| `desktopPssKb` | {'int': 2787} |
| `hostPssKb` | {'int': 2787} |
| `kind` | {'str': 2787} |
| `memAvailableKb` | {'int': 2787} |
| `memTotalKb` | {'int': 2787} |
| `otherPssKb` | {'int': 2787} |
| `processes` | {'int': 2787} |
| `pssFallbackProcesses` | {'int': 2787} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
