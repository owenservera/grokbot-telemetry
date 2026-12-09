# sandbox_telemetry_parse — 2026-12-09 10:40:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3184177 lines=7050
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7036 |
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
| `chromeBrowserPssKb` | {'int': 7036} |
| `chromeGpuPssKb` | {'int': 7036} |
| `chromeOtherPssKb` | {'int': 7036} |
| `chromeProcesses` | {'int': 7036} |
| `chromeProfiles` | {'int': 7036} |
| `chromeRendererMaxPssKb` | {'int': 7036} |
| `chromeRendererPssKb` | {'int': 7036} |
| `chromeRenderers` | {'int': 7036} |
| `chromeTabs` | {'int': 7036} |
| `chromeTabsProbedProfiles` | {'int': 7036} |
| `chromeUtilityPssKb` | {'int': 7036} |
| `desktopPssKb` | {'int': 7036} |
| `hostPssKb` | {'int': 7036} |
| `kind` | {'str': 7036} |
| `memAvailableKb` | {'int': 7036} |
| `memTotalKb` | {'int': 7036} |
| `otherPssKb` | {'int': 7036} |
| `processes` | {'int': 7036} |
| `pssFallbackProcesses` | {'int': 7036} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
