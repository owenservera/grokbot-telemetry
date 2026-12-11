# sandbox_telemetry_parse — 2026-12-11 01:47:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3977614 lines=8806
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8788 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8788} |
| `chromeGpuPssKb` | {'int': 8788} |
| `chromeOtherPssKb` | {'int': 8788} |
| `chromeProcesses` | {'int': 8788} |
| `chromeProfiles` | {'int': 8788} |
| `chromeRendererMaxPssKb` | {'int': 8788} |
| `chromeRendererPssKb` | {'int': 8788} |
| `chromeRenderers` | {'int': 8788} |
| `chromeTabs` | {'int': 8788} |
| `chromeTabsProbedProfiles` | {'int': 8788} |
| `chromeUtilityPssKb` | {'int': 8788} |
| `desktopPssKb` | {'int': 8788} |
| `hostPssKb` | {'int': 8788} |
| `kind` | {'str': 8788} |
| `memAvailableKb` | {'int': 8788} |
| `memTotalKb` | {'int': 8788} |
| `otherPssKb` | {'int': 8788} |
| `processes` | {'int': 8788} |
| `pssFallbackProcesses` | {'int': 8788} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
