# sandbox_telemetry_parse — 2026-12-05 08:48:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1257305 lines=2790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2778 |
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
| `chromeBrowserPssKb` | {'int': 2778} |
| `chromeGpuPssKb` | {'int': 2778} |
| `chromeOtherPssKb` | {'int': 2778} |
| `chromeProcesses` | {'int': 2778} |
| `chromeProfiles` | {'int': 2778} |
| `chromeRendererMaxPssKb` | {'int': 2778} |
| `chromeRendererPssKb` | {'int': 2778} |
| `chromeRenderers` | {'int': 2778} |
| `chromeTabs` | {'int': 2778} |
| `chromeTabsProbedProfiles` | {'int': 2778} |
| `chromeUtilityPssKb` | {'int': 2778} |
| `desktopPssKb` | {'int': 2778} |
| `hostPssKb` | {'int': 2778} |
| `kind` | {'str': 2778} |
| `memAvailableKb` | {'int': 2778} |
| `memTotalKb` | {'int': 2778} |
| `otherPssKb` | {'int': 2778} |
| `processes` | {'int': 2778} |
| `pssFallbackProcesses` | {'int': 2778} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
