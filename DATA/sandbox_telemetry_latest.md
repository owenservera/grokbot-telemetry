# sandbox_telemetry_parse — 2026-12-01 23:11:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2508112 lines=5552
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5542 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5542} |
| `chromeGpuPssKb` | {'int': 5542} |
| `chromeOtherPssKb` | {'int': 5542} |
| `chromeProcesses` | {'int': 5542} |
| `chromeProfiles` | {'int': 5542} |
| `chromeRendererMaxPssKb` | {'int': 5542} |
| `chromeRendererPssKb` | {'int': 5542} |
| `chromeRenderers` | {'int': 5542} |
| `chromeTabs` | {'int': 5542} |
| `chromeTabsProbedProfiles` | {'int': 5542} |
| `chromeUtilityPssKb` | {'int': 5542} |
| `desktopPssKb` | {'int': 5542} |
| `hostPssKb` | {'int': 5542} |
| `kind` | {'str': 5542} |
| `memAvailableKb` | {'int': 5542} |
| `memTotalKb` | {'int': 5542} |
| `otherPssKb` | {'int': 5542} |
| `processes` | {'int': 5542} |
| `pssFallbackProcesses` | {'int': 5542} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
