# sandbox_telemetry_parse — 2026-12-10 16:27:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3787393 lines=8386
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8368 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8368} |
| `chromeGpuPssKb` | {'int': 8368} |
| `chromeOtherPssKb` | {'int': 8368} |
| `chromeProcesses` | {'int': 8368} |
| `chromeProfiles` | {'int': 8368} |
| `chromeRendererMaxPssKb` | {'int': 8368} |
| `chromeRendererPssKb` | {'int': 8368} |
| `chromeRenderers` | {'int': 8368} |
| `chromeTabs` | {'int': 8368} |
| `chromeTabsProbedProfiles` | {'int': 8368} |
| `chromeUtilityPssKb` | {'int': 8368} |
| `desktopPssKb` | {'int': 8368} |
| `hostPssKb` | {'int': 8368} |
| `kind` | {'str': 8368} |
| `memAvailableKb` | {'int': 8368} |
| `memTotalKb` | {'int': 8368} |
| `otherPssKb` | {'int': 8368} |
| `processes` | {'int': 8368} |
| `pssFallbackProcesses` | {'int': 8368} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
