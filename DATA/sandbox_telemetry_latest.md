# sandbox_telemetry_parse — 2026-12-09 02:28:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3024563 lines=6697
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6683 |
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
| `chromeBrowserPssKb` | {'int': 6683} |
| `chromeGpuPssKb` | {'int': 6683} |
| `chromeOtherPssKb` | {'int': 6683} |
| `chromeProcesses` | {'int': 6683} |
| `chromeProfiles` | {'int': 6683} |
| `chromeRendererMaxPssKb` | {'int': 6683} |
| `chromeRendererPssKb` | {'int': 6683} |
| `chromeRenderers` | {'int': 6683} |
| `chromeTabs` | {'int': 6683} |
| `chromeTabsProbedProfiles` | {'int': 6683} |
| `chromeUtilityPssKb` | {'int': 6683} |
| `desktopPssKb` | {'int': 6683} |
| `hostPssKb` | {'int': 6683} |
| `kind` | {'str': 6683} |
| `memAvailableKb` | {'int': 6683} |
| `memTotalKb` | {'int': 6683} |
| `otherPssKb` | {'int': 6683} |
| `processes` | {'int': 6683} |
| `pssFallbackProcesses` | {'int': 6683} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
