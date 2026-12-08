# sandbox_telemetry_parse — 2026-12-08 19:31:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2885250 lines=6389
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6375 |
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
| `chromeBrowserPssKb` | {'int': 6375} |
| `chromeGpuPssKb` | {'int': 6375} |
| `chromeOtherPssKb` | {'int': 6375} |
| `chromeProcesses` | {'int': 6375} |
| `chromeProfiles` | {'int': 6375} |
| `chromeRendererMaxPssKb` | {'int': 6375} |
| `chromeRendererPssKb` | {'int': 6375} |
| `chromeRenderers` | {'int': 6375} |
| `chromeTabs` | {'int': 6375} |
| `chromeTabsProbedProfiles` | {'int': 6375} |
| `chromeUtilityPssKb` | {'int': 6375} |
| `desktopPssKb` | {'int': 6375} |
| `hostPssKb` | {'int': 6375} |
| `kind` | {'str': 6375} |
| `memAvailableKb` | {'int': 6375} |
| `memTotalKb` | {'int': 6375} |
| `otherPssKb` | {'int': 6375} |
| `processes` | {'int': 6375} |
| `pssFallbackProcesses` | {'int': 6375} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
