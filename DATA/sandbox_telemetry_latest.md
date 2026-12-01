# sandbox_telemetry_parse — 2026-12-01 15:17:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2369116 lines=5243
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5235 |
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
| `chromeBrowserPssKb` | {'int': 5235} |
| `chromeGpuPssKb` | {'int': 5235} |
| `chromeOtherPssKb` | {'int': 5235} |
| `chromeProcesses` | {'int': 5235} |
| `chromeProfiles` | {'int': 5235} |
| `chromeRendererMaxPssKb` | {'int': 5235} |
| `chromeRendererPssKb` | {'int': 5235} |
| `chromeRenderers` | {'int': 5235} |
| `chromeTabs` | {'int': 5235} |
| `chromeTabsProbedProfiles` | {'int': 5235} |
| `chromeUtilityPssKb` | {'int': 5235} |
| `desktopPssKb` | {'int': 5235} |
| `hostPssKb` | {'int': 5235} |
| `kind` | {'str': 5235} |
| `memAvailableKb` | {'int': 5235} |
| `memTotalKb` | {'int': 5235} |
| `otherPssKb` | {'int': 5235} |
| `processes` | {'int': 5235} |
| `pssFallbackProcesses` | {'int': 5235} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
