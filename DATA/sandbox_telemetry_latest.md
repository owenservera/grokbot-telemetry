# sandbox_telemetry_parse — 2026-12-04 16:04:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=954804 lines=2121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2109 |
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
| `chromeBrowserPssKb` | {'int': 2109} |
| `chromeGpuPssKb` | {'int': 2109} |
| `chromeOtherPssKb` | {'int': 2109} |
| `chromeProcesses` | {'int': 2109} |
| `chromeProfiles` | {'int': 2109} |
| `chromeRendererMaxPssKb` | {'int': 2109} |
| `chromeRendererPssKb` | {'int': 2109} |
| `chromeRenderers` | {'int': 2109} |
| `chromeTabs` | {'int': 2109} |
| `chromeTabsProbedProfiles` | {'int': 2109} |
| `chromeUtilityPssKb` | {'int': 2109} |
| `desktopPssKb` | {'int': 2109} |
| `hostPssKb` | {'int': 2109} |
| `kind` | {'str': 2109} |
| `memAvailableKb` | {'int': 2109} |
| `memTotalKb` | {'int': 2109} |
| `otherPssKb` | {'int': 2109} |
| `processes` | {'int': 2109} |
| `pssFallbackProcesses` | {'int': 2109} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
