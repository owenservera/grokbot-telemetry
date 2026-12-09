# sandbox_telemetry_parse — 2026-12-09 11:50:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3208150 lines=7103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7089 |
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
| `chromeBrowserPssKb` | {'int': 7089} |
| `chromeGpuPssKb` | {'int': 7089} |
| `chromeOtherPssKb` | {'int': 7089} |
| `chromeProcesses` | {'int': 7089} |
| `chromeProfiles` | {'int': 7089} |
| `chromeRendererMaxPssKb` | {'int': 7089} |
| `chromeRendererPssKb` | {'int': 7089} |
| `chromeRenderers` | {'int': 7089} |
| `chromeTabs` | {'int': 7089} |
| `chromeTabsProbedProfiles` | {'int': 7089} |
| `chromeUtilityPssKb` | {'int': 7089} |
| `desktopPssKb` | {'int': 7089} |
| `hostPssKb` | {'int': 7089} |
| `kind` | {'str': 7089} |
| `memAvailableKb` | {'int': 7089} |
| `memTotalKb` | {'int': 7089} |
| `otherPssKb` | {'int': 7089} |
| `processes` | {'int': 7089} |
| `pssFallbackProcesses` | {'int': 7089} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
