# sandbox_telemetry_parse — 2026-12-06 03:18:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1596924 lines=3541
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3529 |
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
| `chromeBrowserPssKb` | {'int': 3529} |
| `chromeGpuPssKb` | {'int': 3529} |
| `chromeOtherPssKb` | {'int': 3529} |
| `chromeProcesses` | {'int': 3529} |
| `chromeProfiles` | {'int': 3529} |
| `chromeRendererMaxPssKb` | {'int': 3529} |
| `chromeRendererPssKb` | {'int': 3529} |
| `chromeRenderers` | {'int': 3529} |
| `chromeTabs` | {'int': 3529} |
| `chromeTabsProbedProfiles` | {'int': 3529} |
| `chromeUtilityPssKb` | {'int': 3529} |
| `desktopPssKb` | {'int': 3529} |
| `hostPssKb` | {'int': 3529} |
| `kind` | {'str': 3529} |
| `memAvailableKb` | {'int': 3529} |
| `memTotalKb` | {'int': 3529} |
| `otherPssKb` | {'int': 3529} |
| `processes` | {'int': 3529} |
| `pssFallbackProcesses` | {'int': 3529} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
