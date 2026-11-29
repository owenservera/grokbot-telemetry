# sandbox_telemetry_parse — 2026-11-29 13:17:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1404616 lines=3111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3103 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3103} |
| `chromeGpuPssKb` | {'int': 3103} |
| `chromeOtherPssKb` | {'int': 3103} |
| `chromeProcesses` | {'int': 3103} |
| `chromeProfiles` | {'int': 3103} |
| `chromeRendererMaxPssKb` | {'int': 3103} |
| `chromeRendererPssKb` | {'int': 3103} |
| `chromeRenderers` | {'int': 3103} |
| `chromeTabs` | {'int': 3103} |
| `chromeTabsProbedProfiles` | {'int': 3103} |
| `chromeUtilityPssKb` | {'int': 3103} |
| `desktopPssKb` | {'int': 3103} |
| `hostPssKb` | {'int': 3103} |
| `kind` | {'str': 3103} |
| `memAvailableKb` | {'int': 3103} |
| `memTotalKb` | {'int': 3103} |
| `otherPssKb` | {'int': 3103} |
| `processes` | {'int': 3103} |
| `pssFallbackProcesses` | {'int': 3103} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
