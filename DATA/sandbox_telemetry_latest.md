# sandbox_telemetry_parse — 2026-12-09 08:38:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3144838 lines=6963
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6949 |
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
| `chromeBrowserPssKb` | {'int': 6949} |
| `chromeGpuPssKb` | {'int': 6949} |
| `chromeOtherPssKb` | {'int': 6949} |
| `chromeProcesses` | {'int': 6949} |
| `chromeProfiles` | {'int': 6949} |
| `chromeRendererMaxPssKb` | {'int': 6949} |
| `chromeRendererPssKb` | {'int': 6949} |
| `chromeRenderers` | {'int': 6949} |
| `chromeTabs` | {'int': 6949} |
| `chromeTabsProbedProfiles` | {'int': 6949} |
| `chromeUtilityPssKb` | {'int': 6949} |
| `desktopPssKb` | {'int': 6949} |
| `hostPssKb` | {'int': 6949} |
| `kind` | {'str': 6949} |
| `memAvailableKb` | {'int': 6949} |
| `memTotalKb` | {'int': 6949} |
| `otherPssKb` | {'int': 6949} |
| `processes` | {'int': 6949} |
| `pssFallbackProcesses` | {'int': 6949} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
