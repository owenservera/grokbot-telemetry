# sandbox_telemetry_parse — 2026-12-09 08:47:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3148002 lines=6970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6956 |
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
| `chromeBrowserPssKb` | {'int': 6956} |
| `chromeGpuPssKb` | {'int': 6956} |
| `chromeOtherPssKb` | {'int': 6956} |
| `chromeProcesses` | {'int': 6956} |
| `chromeProfiles` | {'int': 6956} |
| `chromeRendererMaxPssKb` | {'int': 6956} |
| `chromeRendererPssKb` | {'int': 6956} |
| `chromeRenderers` | {'int': 6956} |
| `chromeTabs` | {'int': 6956} |
| `chromeTabsProbedProfiles` | {'int': 6956} |
| `chromeUtilityPssKb` | {'int': 6956} |
| `desktopPssKb` | {'int': 6956} |
| `hostPssKb` | {'int': 6956} |
| `kind` | {'str': 6956} |
| `memAvailableKb` | {'int': 6956} |
| `memTotalKb` | {'int': 6956} |
| `otherPssKb` | {'int': 6956} |
| `processes` | {'int': 6956} |
| `pssFallbackProcesses` | {'int': 6956} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
