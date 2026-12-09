# sandbox_telemetry_parse — 2026-12-09 09:50:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3167900 lines=7014
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7000 |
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
| `chromeBrowserPssKb` | {'int': 7000} |
| `chromeGpuPssKb` | {'int': 7000} |
| `chromeOtherPssKb` | {'int': 7000} |
| `chromeProcesses` | {'int': 7000} |
| `chromeProfiles` | {'int': 7000} |
| `chromeRendererMaxPssKb` | {'int': 7000} |
| `chromeRendererPssKb` | {'int': 7000} |
| `chromeRenderers` | {'int': 7000} |
| `chromeTabs` | {'int': 7000} |
| `chromeTabsProbedProfiles` | {'int': 7000} |
| `chromeUtilityPssKb` | {'int': 7000} |
| `desktopPssKb` | {'int': 7000} |
| `hostPssKb` | {'int': 7000} |
| `kind` | {'str': 7000} |
| `memAvailableKb` | {'int': 7000} |
| `memTotalKb` | {'int': 7000} |
| `otherPssKb` | {'int': 7000} |
| `processes` | {'int': 7000} |
| `pssFallbackProcesses` | {'int': 7000} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
