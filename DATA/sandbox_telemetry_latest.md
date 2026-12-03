# sandbox_telemetry_parse — 2026-12-03 16:18:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=493789 lines=1100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1090 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1090} |
| `chromeGpuPssKb` | {'int': 1090} |
| `chromeOtherPssKb` | {'int': 1090} |
| `chromeProcesses` | {'int': 1090} |
| `chromeProfiles` | {'int': 1090} |
| `chromeRendererMaxPssKb` | {'int': 1090} |
| `chromeRendererPssKb` | {'int': 1090} |
| `chromeRenderers` | {'int': 1090} |
| `chromeTabs` | {'int': 1090} |
| `chromeTabsProbedProfiles` | {'int': 1090} |
| `chromeUtilityPssKb` | {'int': 1090} |
| `desktopPssKb` | {'int': 1090} |
| `hostPssKb` | {'int': 1090} |
| `kind` | {'str': 1090} |
| `memAvailableKb` | {'int': 1090} |
| `memTotalKb` | {'int': 1090} |
| `otherPssKb` | {'int': 1090} |
| `processes` | {'int': 1090} |
| `pssFallbackProcesses` | {'int': 1090} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
