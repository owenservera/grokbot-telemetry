# sandbox_telemetry_parse — 2026-12-09 14:13:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3255193 lines=7207
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7193 |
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
| `chromeBrowserPssKb` | {'int': 7193} |
| `chromeGpuPssKb` | {'int': 7193} |
| `chromeOtherPssKb` | {'int': 7193} |
| `chromeProcesses` | {'int': 7193} |
| `chromeProfiles` | {'int': 7193} |
| `chromeRendererMaxPssKb` | {'int': 7193} |
| `chromeRendererPssKb` | {'int': 7193} |
| `chromeRenderers` | {'int': 7193} |
| `chromeTabs` | {'int': 7193} |
| `chromeTabsProbedProfiles` | {'int': 7193} |
| `chromeUtilityPssKb` | {'int': 7193} |
| `desktopPssKb` | {'int': 7193} |
| `hostPssKb` | {'int': 7193} |
| `kind` | {'str': 7193} |
| `memAvailableKb` | {'int': 7193} |
| `memTotalKb` | {'int': 7193} |
| `otherPssKb` | {'int': 7193} |
| `processes` | {'int': 7193} |
| `pssFallbackProcesses` | {'int': 7193} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
