# sandbox_telemetry_parse — 2026-12-06 09:00:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1695056 lines=3758
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3746 |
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
| `chromeBrowserPssKb` | {'int': 3746} |
| `chromeGpuPssKb` | {'int': 3746} |
| `chromeOtherPssKb` | {'int': 3746} |
| `chromeProcesses` | {'int': 3746} |
| `chromeProfiles` | {'int': 3746} |
| `chromeRendererMaxPssKb` | {'int': 3746} |
| `chromeRendererPssKb` | {'int': 3746} |
| `chromeRenderers` | {'int': 3746} |
| `chromeTabs` | {'int': 3746} |
| `chromeTabsProbedProfiles` | {'int': 3746} |
| `chromeUtilityPssKb` | {'int': 3746} |
| `desktopPssKb` | {'int': 3746} |
| `hostPssKb` | {'int': 3746} |
| `kind` | {'str': 3746} |
| `memAvailableKb` | {'int': 3746} |
| `memTotalKb` | {'int': 3746} |
| `otherPssKb` | {'int': 3746} |
| `processes` | {'int': 3746} |
| `pssFallbackProcesses` | {'int': 3746} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
