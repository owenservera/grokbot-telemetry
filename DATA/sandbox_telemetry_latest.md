# sandbox_telemetry_parse — 2026-12-08 05:37:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2610024 lines=5779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5767 |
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
| `chromeBrowserPssKb` | {'int': 5767} |
| `chromeGpuPssKb` | {'int': 5767} |
| `chromeOtherPssKb` | {'int': 5767} |
| `chromeProcesses` | {'int': 5767} |
| `chromeProfiles` | {'int': 5767} |
| `chromeRendererMaxPssKb` | {'int': 5767} |
| `chromeRendererPssKb` | {'int': 5767} |
| `chromeRenderers` | {'int': 5767} |
| `chromeTabs` | {'int': 5767} |
| `chromeTabsProbedProfiles` | {'int': 5767} |
| `chromeUtilityPssKb` | {'int': 5767} |
| `desktopPssKb` | {'int': 5767} |
| `hostPssKb` | {'int': 5767} |
| `kind` | {'str': 5767} |
| `memAvailableKb` | {'int': 5767} |
| `memTotalKb` | {'int': 5767} |
| `otherPssKb` | {'int': 5767} |
| `processes` | {'int': 5767} |
| `pssFallbackProcesses` | {'int': 5767} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
