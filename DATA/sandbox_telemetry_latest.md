# sandbox_telemetry_parse — 2026-12-08 06:54:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2638514 lines=5842
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5830 |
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
| `chromeBrowserPssKb` | {'int': 5830} |
| `chromeGpuPssKb` | {'int': 5830} |
| `chromeOtherPssKb` | {'int': 5830} |
| `chromeProcesses` | {'int': 5830} |
| `chromeProfiles` | {'int': 5830} |
| `chromeRendererMaxPssKb` | {'int': 5830} |
| `chromeRendererPssKb` | {'int': 5830} |
| `chromeRenderers` | {'int': 5830} |
| `chromeTabs` | {'int': 5830} |
| `chromeTabsProbedProfiles` | {'int': 5830} |
| `chromeUtilityPssKb` | {'int': 5830} |
| `desktopPssKb` | {'int': 5830} |
| `hostPssKb` | {'int': 5830} |
| `kind` | {'str': 5830} |
| `memAvailableKb` | {'int': 5830} |
| `memTotalKb` | {'int': 5830} |
| `otherPssKb` | {'int': 5830} |
| `processes` | {'int': 5830} |
| `pssFallbackProcesses` | {'int': 5830} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
