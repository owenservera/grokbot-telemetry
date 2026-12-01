# sandbox_telemetry_parse — 2026-12-01 17:41:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2413167 lines=5342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5332 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5332} |
| `chromeGpuPssKb` | {'int': 5332} |
| `chromeOtherPssKb` | {'int': 5332} |
| `chromeProcesses` | {'int': 5332} |
| `chromeProfiles` | {'int': 5332} |
| `chromeRendererMaxPssKb` | {'int': 5332} |
| `chromeRendererPssKb` | {'int': 5332} |
| `chromeRenderers` | {'int': 5332} |
| `chromeTabs` | {'int': 5332} |
| `chromeTabsProbedProfiles` | {'int': 5332} |
| `chromeUtilityPssKb` | {'int': 5332} |
| `desktopPssKb` | {'int': 5332} |
| `hostPssKb` | {'int': 5332} |
| `kind` | {'str': 5332} |
| `memAvailableKb` | {'int': 5332} |
| `memTotalKb` | {'int': 5332} |
| `otherPssKb` | {'int': 5332} |
| `processes` | {'int': 5332} |
| `pssFallbackProcesses` | {'int': 5332} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
