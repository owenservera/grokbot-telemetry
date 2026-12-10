# sandbox_telemetry_parse — 2026-12-10 02:49:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3502480 lines=7755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7739 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7739} |
| `chromeGpuPssKb` | {'int': 7739} |
| `chromeOtherPssKb` | {'int': 7739} |
| `chromeProcesses` | {'int': 7739} |
| `chromeProfiles` | {'int': 7739} |
| `chromeRendererMaxPssKb` | {'int': 7739} |
| `chromeRendererPssKb` | {'int': 7739} |
| `chromeRenderers` | {'int': 7739} |
| `chromeTabs` | {'int': 7739} |
| `chromeTabsProbedProfiles` | {'int': 7739} |
| `chromeUtilityPssKb` | {'int': 7739} |
| `desktopPssKb` | {'int': 7739} |
| `hostPssKb` | {'int': 7739} |
| `kind` | {'str': 7739} |
| `memAvailableKb` | {'int': 7739} |
| `memTotalKb` | {'int': 7739} |
| `otherPssKb` | {'int': 7739} |
| `processes` | {'int': 7739} |
| `pssFallbackProcesses` | {'int': 7739} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
