# sandbox_telemetry_parse — 2026-12-06 11:17:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1744838 lines=3868
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3856 |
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
| `chromeBrowserPssKb` | {'int': 3856} |
| `chromeGpuPssKb` | {'int': 3856} |
| `chromeOtherPssKb` | {'int': 3856} |
| `chromeProcesses` | {'int': 3856} |
| `chromeProfiles` | {'int': 3856} |
| `chromeRendererMaxPssKb` | {'int': 3856} |
| `chromeRendererPssKb` | {'int': 3856} |
| `chromeRenderers` | {'int': 3856} |
| `chromeTabs` | {'int': 3856} |
| `chromeTabsProbedProfiles` | {'int': 3856} |
| `chromeUtilityPssKb` | {'int': 3856} |
| `desktopPssKb` | {'int': 3856} |
| `hostPssKb` | {'int': 3856} |
| `kind` | {'str': 3856} |
| `memAvailableKb` | {'int': 3856} |
| `memTotalKb` | {'int': 3856} |
| `otherPssKb` | {'int': 3856} |
| `processes` | {'int': 3856} |
| `pssFallbackProcesses` | {'int': 3856} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
