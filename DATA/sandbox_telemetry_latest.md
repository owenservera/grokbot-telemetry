# sandbox_telemetry_parse — 2026-12-09 02:34:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3027275 lines=6703
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6689 |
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
| `chromeBrowserPssKb` | {'int': 6689} |
| `chromeGpuPssKb` | {'int': 6689} |
| `chromeOtherPssKb` | {'int': 6689} |
| `chromeProcesses` | {'int': 6689} |
| `chromeProfiles` | {'int': 6689} |
| `chromeRendererMaxPssKb` | {'int': 6689} |
| `chromeRendererPssKb` | {'int': 6689} |
| `chromeRenderers` | {'int': 6689} |
| `chromeTabs` | {'int': 6689} |
| `chromeTabsProbedProfiles` | {'int': 6689} |
| `chromeUtilityPssKb` | {'int': 6689} |
| `desktopPssKb` | {'int': 6689} |
| `hostPssKb` | {'int': 6689} |
| `kind` | {'str': 6689} |
| `memAvailableKb` | {'int': 6689} |
| `memTotalKb` | {'int': 6689} |
| `otherPssKb` | {'int': 6689} |
| `processes` | {'int': 6689} |
| `pssFallbackProcesses` | {'int': 6689} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
