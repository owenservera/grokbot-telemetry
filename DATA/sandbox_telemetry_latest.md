# sandbox_telemetry_parse — 2026-12-08 12:12:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2747997 lines=6084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6072 |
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
| `chromeBrowserPssKb` | {'int': 6072} |
| `chromeGpuPssKb` | {'int': 6072} |
| `chromeOtherPssKb` | {'int': 6072} |
| `chromeProcesses` | {'int': 6072} |
| `chromeProfiles` | {'int': 6072} |
| `chromeRendererMaxPssKb` | {'int': 6072} |
| `chromeRendererPssKb` | {'int': 6072} |
| `chromeRenderers` | {'int': 6072} |
| `chromeTabs` | {'int': 6072} |
| `chromeTabsProbedProfiles` | {'int': 6072} |
| `chromeUtilityPssKb` | {'int': 6072} |
| `desktopPssKb` | {'int': 6072} |
| `hostPssKb` | {'int': 6072} |
| `kind` | {'str': 6072} |
| `memAvailableKb` | {'int': 6072} |
| `memTotalKb` | {'int': 6072} |
| `otherPssKb` | {'int': 6072} |
| `processes` | {'int': 6072} |
| `pssFallbackProcesses` | {'int': 6072} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
