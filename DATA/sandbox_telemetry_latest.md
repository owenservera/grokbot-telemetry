# sandbox_telemetry_parse — 2026-12-08 22:03:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2934559 lines=6498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6484 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6484} |
| `chromeGpuPssKb` | {'int': 6484} |
| `chromeOtherPssKb` | {'int': 6484} |
| `chromeProcesses` | {'int': 6484} |
| `chromeProfiles` | {'int': 6484} |
| `chromeRendererMaxPssKb` | {'int': 6484} |
| `chromeRendererPssKb` | {'int': 6484} |
| `chromeRenderers` | {'int': 6484} |
| `chromeTabs` | {'int': 6484} |
| `chromeTabsProbedProfiles` | {'int': 6484} |
| `chromeUtilityPssKb` | {'int': 6484} |
| `desktopPssKb` | {'int': 6484} |
| `hostPssKb` | {'int': 6484} |
| `kind` | {'str': 6484} |
| `memAvailableKb` | {'int': 6484} |
| `memTotalKb` | {'int': 6484} |
| `otherPssKb` | {'int': 6484} |
| `processes` | {'int': 6484} |
| `pssFallbackProcesses` | {'int': 6484} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
