# sandbox_telemetry_parse — 2026-12-06 09:51:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1715873 lines=3804
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3792 |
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
| `chromeBrowserPssKb` | {'int': 3792} |
| `chromeGpuPssKb` | {'int': 3792} |
| `chromeOtherPssKb` | {'int': 3792} |
| `chromeProcesses` | {'int': 3792} |
| `chromeProfiles` | {'int': 3792} |
| `chromeRendererMaxPssKb` | {'int': 3792} |
| `chromeRendererPssKb` | {'int': 3792} |
| `chromeRenderers` | {'int': 3792} |
| `chromeTabs` | {'int': 3792} |
| `chromeTabsProbedProfiles` | {'int': 3792} |
| `chromeUtilityPssKb` | {'int': 3792} |
| `desktopPssKb` | {'int': 3792} |
| `hostPssKb` | {'int': 3792} |
| `kind` | {'str': 3792} |
| `memAvailableKb` | {'int': 3792} |
| `memTotalKb` | {'int': 3792} |
| `otherPssKb` | {'int': 3792} |
| `processes` | {'int': 3792} |
| `pssFallbackProcesses` | {'int': 3792} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
