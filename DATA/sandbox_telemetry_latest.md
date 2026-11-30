# sandbox_telemetry_parse — 2026-11-30 05:54:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1728182 lines=3826
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3818 |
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
| `chromeBrowserPssKb` | {'int': 3818} |
| `chromeGpuPssKb` | {'int': 3818} |
| `chromeOtherPssKb` | {'int': 3818} |
| `chromeProcesses` | {'int': 3818} |
| `chromeProfiles` | {'int': 3818} |
| `chromeRendererMaxPssKb` | {'int': 3818} |
| `chromeRendererPssKb` | {'int': 3818} |
| `chromeRenderers` | {'int': 3818} |
| `chromeTabs` | {'int': 3818} |
| `chromeTabsProbedProfiles` | {'int': 3818} |
| `chromeUtilityPssKb` | {'int': 3818} |
| `desktopPssKb` | {'int': 3818} |
| `hostPssKb` | {'int': 3818} |
| `kind` | {'str': 3818} |
| `memAvailableKb` | {'int': 3818} |
| `memTotalKb` | {'int': 3818} |
| `otherPssKb` | {'int': 3818} |
| `processes` | {'int': 3818} |
| `pssFallbackProcesses` | {'int': 3818} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
