# sandbox_telemetry_parse — 2026-12-06 02:39:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1585622 lines=3516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3504 |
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
| `chromeBrowserPssKb` | {'int': 3504} |
| `chromeGpuPssKb` | {'int': 3504} |
| `chromeOtherPssKb` | {'int': 3504} |
| `chromeProcesses` | {'int': 3504} |
| `chromeProfiles` | {'int': 3504} |
| `chromeRendererMaxPssKb` | {'int': 3504} |
| `chromeRendererPssKb` | {'int': 3504} |
| `chromeRenderers` | {'int': 3504} |
| `chromeTabs` | {'int': 3504} |
| `chromeTabsProbedProfiles` | {'int': 3504} |
| `chromeUtilityPssKb` | {'int': 3504} |
| `desktopPssKb` | {'int': 3504} |
| `hostPssKb` | {'int': 3504} |
| `kind` | {'str': 3504} |
| `memAvailableKb` | {'int': 3504} |
| `memTotalKb` | {'int': 3504} |
| `otherPssKb` | {'int': 3504} |
| `processes` | {'int': 3504} |
| `pssFallbackProcesses` | {'int': 3504} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
