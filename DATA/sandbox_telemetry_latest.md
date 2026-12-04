# sandbox_telemetry_parse — 2026-12-04 13:33:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=900984 lines=2002
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1990 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 1990} |
| `chromeGpuPssKb` | {'int': 1990} |
| `chromeOtherPssKb` | {'int': 1990} |
| `chromeProcesses` | {'int': 1990} |
| `chromeProfiles` | {'int': 1990} |
| `chromeRendererMaxPssKb` | {'int': 1990} |
| `chromeRendererPssKb` | {'int': 1990} |
| `chromeRenderers` | {'int': 1990} |
| `chromeTabs` | {'int': 1990} |
| `chromeTabsProbedProfiles` | {'int': 1990} |
| `chromeUtilityPssKb` | {'int': 1990} |
| `desktopPssKb` | {'int': 1990} |
| `hostPssKb` | {'int': 1990} |
| `kind` | {'str': 1990} |
| `memAvailableKb` | {'int': 1990} |
| `memTotalKb` | {'int': 1990} |
| `otherPssKb` | {'int': 1990} |
| `processes` | {'int': 1990} |
| `pssFallbackProcesses` | {'int': 1990} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
