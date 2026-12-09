# sandbox_telemetry_parse — 2026-12-09 06:46:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3107312 lines=6880
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6866 |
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
| `chromeBrowserPssKb` | {'int': 6866} |
| `chromeGpuPssKb` | {'int': 6866} |
| `chromeOtherPssKb` | {'int': 6866} |
| `chromeProcesses` | {'int': 6866} |
| `chromeProfiles` | {'int': 6866} |
| `chromeRendererMaxPssKb` | {'int': 6866} |
| `chromeRendererPssKb` | {'int': 6866} |
| `chromeRenderers` | {'int': 6866} |
| `chromeTabs` | {'int': 6866} |
| `chromeTabsProbedProfiles` | {'int': 6866} |
| `chromeUtilityPssKb` | {'int': 6866} |
| `desktopPssKb` | {'int': 6866} |
| `hostPssKb` | {'int': 6866} |
| `kind` | {'str': 6866} |
| `memAvailableKb` | {'int': 6866} |
| `memTotalKb` | {'int': 6866} |
| `otherPssKb` | {'int': 6866} |
| `processes` | {'int': 6866} |
| `pssFallbackProcesses` | {'int': 6866} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
