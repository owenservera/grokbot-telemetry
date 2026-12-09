# sandbox_telemetry_parse — 2026-12-09 15:03:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3272377 lines=7245
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7231 |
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
| `chromeBrowserPssKb` | {'int': 7231} |
| `chromeGpuPssKb` | {'int': 7231} |
| `chromeOtherPssKb` | {'int': 7231} |
| `chromeProcesses` | {'int': 7231} |
| `chromeProfiles` | {'int': 7231} |
| `chromeRendererMaxPssKb` | {'int': 7231} |
| `chromeRendererPssKb` | {'int': 7231} |
| `chromeRenderers` | {'int': 7231} |
| `chromeTabs` | {'int': 7231} |
| `chromeTabsProbedProfiles` | {'int': 7231} |
| `chromeUtilityPssKb` | {'int': 7231} |
| `desktopPssKb` | {'int': 7231} |
| `hostPssKb` | {'int': 7231} |
| `kind` | {'str': 7231} |
| `memAvailableKb` | {'int': 7231} |
| `memTotalKb` | {'int': 7231} |
| `otherPssKb` | {'int': 7231} |
| `processes` | {'int': 7231} |
| `pssFallbackProcesses` | {'int': 7231} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
