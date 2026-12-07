# sandbox_telemetry_parse — 2026-12-07 19:38:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2398103 lines=5311
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5299 |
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
| `chromeBrowserPssKb` | {'int': 5299} |
| `chromeGpuPssKb` | {'int': 5299} |
| `chromeOtherPssKb` | {'int': 5299} |
| `chromeProcesses` | {'int': 5299} |
| `chromeProfiles` | {'int': 5299} |
| `chromeRendererMaxPssKb` | {'int': 5299} |
| `chromeRendererPssKb` | {'int': 5299} |
| `chromeRenderers` | {'int': 5299} |
| `chromeTabs` | {'int': 5299} |
| `chromeTabsProbedProfiles` | {'int': 5299} |
| `chromeUtilityPssKb` | {'int': 5299} |
| `desktopPssKb` | {'int': 5299} |
| `hostPssKb` | {'int': 5299} |
| `kind` | {'str': 5299} |
| `memAvailableKb` | {'int': 5299} |
| `memTotalKb` | {'int': 5299} |
| `otherPssKb` | {'int': 5299} |
| `processes` | {'int': 5299} |
| `pssFallbackProcesses` | {'int': 5299} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
