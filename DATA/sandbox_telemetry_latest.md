# sandbox_telemetry_parse — 2026-12-09 13:22:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3238899 lines=7171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7157 |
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
| `chromeBrowserPssKb` | {'int': 7157} |
| `chromeGpuPssKb` | {'int': 7157} |
| `chromeOtherPssKb` | {'int': 7157} |
| `chromeProcesses` | {'int': 7157} |
| `chromeProfiles` | {'int': 7157} |
| `chromeRendererMaxPssKb` | {'int': 7157} |
| `chromeRendererPssKb` | {'int': 7157} |
| `chromeRenderers` | {'int': 7157} |
| `chromeTabs` | {'int': 7157} |
| `chromeTabsProbedProfiles` | {'int': 7157} |
| `chromeUtilityPssKb` | {'int': 7157} |
| `desktopPssKb` | {'int': 7157} |
| `hostPssKb` | {'int': 7157} |
| `kind` | {'str': 7157} |
| `memAvailableKb` | {'int': 7157} |
| `memTotalKb` | {'int': 7157} |
| `otherPssKb` | {'int': 7157} |
| `processes` | {'int': 7157} |
| `pssFallbackProcesses` | {'int': 7157} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
