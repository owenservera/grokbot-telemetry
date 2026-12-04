# sandbox_telemetry_parse — 2026-12-04 14:03:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=912294 lines=2027
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2015 |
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
| `chromeBrowserPssKb` | {'int': 2015} |
| `chromeGpuPssKb` | {'int': 2015} |
| `chromeOtherPssKb` | {'int': 2015} |
| `chromeProcesses` | {'int': 2015} |
| `chromeProfiles` | {'int': 2015} |
| `chromeRendererMaxPssKb` | {'int': 2015} |
| `chromeRendererPssKb` | {'int': 2015} |
| `chromeRenderers` | {'int': 2015} |
| `chromeTabs` | {'int': 2015} |
| `chromeTabsProbedProfiles` | {'int': 2015} |
| `chromeUtilityPssKb` | {'int': 2015} |
| `desktopPssKb` | {'int': 2015} |
| `hostPssKb` | {'int': 2015} |
| `kind` | {'str': 2015} |
| `memAvailableKb` | {'int': 2015} |
| `memTotalKb` | {'int': 2015} |
| `otherPssKb` | {'int': 2015} |
| `processes` | {'int': 2015} |
| `pssFallbackProcesses` | {'int': 2015} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
