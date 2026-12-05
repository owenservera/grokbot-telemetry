# sandbox_telemetry_parse — 2026-12-05 06:53:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1225208 lines=2719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2707 |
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
| `chromeBrowserPssKb` | {'int': 2707} |
| `chromeGpuPssKb` | {'int': 2707} |
| `chromeOtherPssKb` | {'int': 2707} |
| `chromeProcesses` | {'int': 2707} |
| `chromeProfiles` | {'int': 2707} |
| `chromeRendererMaxPssKb` | {'int': 2707} |
| `chromeRendererPssKb` | {'int': 2707} |
| `chromeRenderers` | {'int': 2707} |
| `chromeTabs` | {'int': 2707} |
| `chromeTabsProbedProfiles` | {'int': 2707} |
| `chromeUtilityPssKb` | {'int': 2707} |
| `desktopPssKb` | {'int': 2707} |
| `hostPssKb` | {'int': 2707} |
| `kind` | {'str': 2707} |
| `memAvailableKb` | {'int': 2707} |
| `memTotalKb` | {'int': 2707} |
| `otherPssKb` | {'int': 2707} |
| `processes` | {'int': 2707} |
| `pssFallbackProcesses` | {'int': 2707} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
