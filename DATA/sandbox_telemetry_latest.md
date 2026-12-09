# sandbox_telemetry_parse — 2026-12-09 15:20:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3276907 lines=7255
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7241 |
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
| `chromeBrowserPssKb` | {'int': 7241} |
| `chromeGpuPssKb` | {'int': 7241} |
| `chromeOtherPssKb` | {'int': 7241} |
| `chromeProcesses` | {'int': 7241} |
| `chromeProfiles` | {'int': 7241} |
| `chromeRendererMaxPssKb` | {'int': 7241} |
| `chromeRendererPssKb` | {'int': 7241} |
| `chromeRenderers` | {'int': 7241} |
| `chromeTabs` | {'int': 7241} |
| `chromeTabsProbedProfiles` | {'int': 7241} |
| `chromeUtilityPssKb` | {'int': 7241} |
| `desktopPssKb` | {'int': 7241} |
| `hostPssKb` | {'int': 7241} |
| `kind` | {'str': 7241} |
| `memAvailableKb` | {'int': 7241} |
| `memTotalKb` | {'int': 7241} |
| `otherPssKb` | {'int': 7241} |
| `processes` | {'int': 7241} |
| `pssFallbackProcesses` | {'int': 7241} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
