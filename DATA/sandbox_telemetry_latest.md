# sandbox_telemetry_parse — 2026-12-08 07:01:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2640778 lines=5847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5835 |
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
| `chromeBrowserPssKb` | {'int': 5835} |
| `chromeGpuPssKb` | {'int': 5835} |
| `chromeOtherPssKb` | {'int': 5835} |
| `chromeProcesses` | {'int': 5835} |
| `chromeProfiles` | {'int': 5835} |
| `chromeRendererMaxPssKb` | {'int': 5835} |
| `chromeRendererPssKb` | {'int': 5835} |
| `chromeRenderers` | {'int': 5835} |
| `chromeTabs` | {'int': 5835} |
| `chromeTabsProbedProfiles` | {'int': 5835} |
| `chromeUtilityPssKb` | {'int': 5835} |
| `desktopPssKb` | {'int': 5835} |
| `hostPssKb` | {'int': 5835} |
| `kind` | {'str': 5835} |
| `memAvailableKb` | {'int': 5835} |
| `memTotalKb` | {'int': 5835} |
| `otherPssKb` | {'int': 5835} |
| `processes` | {'int': 5835} |
| `pssFallbackProcesses` | {'int': 5835} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
