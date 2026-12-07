# sandbox_telemetry_parse — 2026-12-07 22:39:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2452460 lines=5431
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5419 |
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
| `chromeBrowserPssKb` | {'int': 5419} |
| `chromeGpuPssKb` | {'int': 5419} |
| `chromeOtherPssKb` | {'int': 5419} |
| `chromeProcesses` | {'int': 5419} |
| `chromeProfiles` | {'int': 5419} |
| `chromeRendererMaxPssKb` | {'int': 5419} |
| `chromeRendererPssKb` | {'int': 5419} |
| `chromeRenderers` | {'int': 5419} |
| `chromeTabs` | {'int': 5419} |
| `chromeTabsProbedProfiles` | {'int': 5419} |
| `chromeUtilityPssKb` | {'int': 5419} |
| `desktopPssKb` | {'int': 5419} |
| `hostPssKb` | {'int': 5419} |
| `kind` | {'str': 5419} |
| `memAvailableKb` | {'int': 5419} |
| `memTotalKb` | {'int': 5419} |
| `otherPssKb` | {'int': 5419} |
| `processes` | {'int': 5419} |
| `pssFallbackProcesses` | {'int': 5419} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
