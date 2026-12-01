# sandbox_telemetry_parse — 2026-12-01 14:37:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2356904 lines=5216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5208 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 5208} |
| `chromeGpuPssKb` | {'int': 5208} |
| `chromeOtherPssKb` | {'int': 5208} |
| `chromeProcesses` | {'int': 5208} |
| `chromeProfiles` | {'int': 5208} |
| `chromeRendererMaxPssKb` | {'int': 5208} |
| `chromeRendererPssKb` | {'int': 5208} |
| `chromeRenderers` | {'int': 5208} |
| `chromeTabs` | {'int': 5208} |
| `chromeTabsProbedProfiles` | {'int': 5208} |
| `chromeUtilityPssKb` | {'int': 5208} |
| `desktopPssKb` | {'int': 5208} |
| `hostPssKb` | {'int': 5208} |
| `kind` | {'str': 5208} |
| `memAvailableKb` | {'int': 5208} |
| `memTotalKb` | {'int': 5208} |
| `otherPssKb` | {'int': 5208} |
| `processes` | {'int': 5208} |
| `pssFallbackProcesses` | {'int': 5208} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
