# sandbox_telemetry_parse — 2026-12-01 23:34:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2518078 lines=5574
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5564 |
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
| `chromeBrowserPssKb` | {'int': 5564} |
| `chromeGpuPssKb` | {'int': 5564} |
| `chromeOtherPssKb` | {'int': 5564} |
| `chromeProcesses` | {'int': 5564} |
| `chromeProfiles` | {'int': 5564} |
| `chromeRendererMaxPssKb` | {'int': 5564} |
| `chromeRendererPssKb` | {'int': 5564} |
| `chromeRenderers` | {'int': 5564} |
| `chromeTabs` | {'int': 5564} |
| `chromeTabsProbedProfiles` | {'int': 5564} |
| `chromeUtilityPssKb` | {'int': 5564} |
| `desktopPssKb` | {'int': 5564} |
| `hostPssKb` | {'int': 5564} |
| `kind` | {'str': 5564} |
| `memAvailableKb` | {'int': 5564} |
| `memTotalKb` | {'int': 5564} |
| `otherPssKb` | {'int': 5564} |
| `processes` | {'int': 5564} |
| `pssFallbackProcesses` | {'int': 5564} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
