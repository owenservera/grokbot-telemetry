# sandbox_telemetry_parse — 2026-12-09 07:03:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3112287 lines=6891
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6877 |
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
| `chromeBrowserPssKb` | {'int': 6877} |
| `chromeGpuPssKb` | {'int': 6877} |
| `chromeOtherPssKb` | {'int': 6877} |
| `chromeProcesses` | {'int': 6877} |
| `chromeProfiles` | {'int': 6877} |
| `chromeRendererMaxPssKb` | {'int': 6877} |
| `chromeRendererPssKb` | {'int': 6877} |
| `chromeRenderers` | {'int': 6877} |
| `chromeTabs` | {'int': 6877} |
| `chromeTabsProbedProfiles` | {'int': 6877} |
| `chromeUtilityPssKb` | {'int': 6877} |
| `desktopPssKb` | {'int': 6877} |
| `hostPssKb` | {'int': 6877} |
| `kind` | {'str': 6877} |
| `memAvailableKb` | {'int': 6877} |
| `memTotalKb` | {'int': 6877} |
| `otherPssKb` | {'int': 6877} |
| `processes` | {'int': 6877} |
| `pssFallbackProcesses` | {'int': 6877} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
