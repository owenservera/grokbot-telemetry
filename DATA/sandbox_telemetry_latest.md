# sandbox_telemetry_parse — 2026-12-09 06:46:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3107764 lines=6881
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6867 |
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
| `chromeBrowserPssKb` | {'int': 6867} |
| `chromeGpuPssKb` | {'int': 6867} |
| `chromeOtherPssKb` | {'int': 6867} |
| `chromeProcesses` | {'int': 6867} |
| `chromeProfiles` | {'int': 6867} |
| `chromeRendererMaxPssKb` | {'int': 6867} |
| `chromeRendererPssKb` | {'int': 6867} |
| `chromeRenderers` | {'int': 6867} |
| `chromeTabs` | {'int': 6867} |
| `chromeTabsProbedProfiles` | {'int': 6867} |
| `chromeUtilityPssKb` | {'int': 6867} |
| `desktopPssKb` | {'int': 6867} |
| `hostPssKb` | {'int': 6867} |
| `kind` | {'str': 6867} |
| `memAvailableKb` | {'int': 6867} |
| `memTotalKb` | {'int': 6867} |
| `otherPssKb` | {'int': 6867} |
| `processes` | {'int': 6867} |
| `pssFallbackProcesses` | {'int': 6867} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
