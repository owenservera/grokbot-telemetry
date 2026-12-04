# sandbox_telemetry_parse — 2026-12-04 18:03:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=994606 lines=2209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2197 |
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
| `chromeBrowserPssKb` | {'int': 2197} |
| `chromeGpuPssKb` | {'int': 2197} |
| `chromeOtherPssKb` | {'int': 2197} |
| `chromeProcesses` | {'int': 2197} |
| `chromeProfiles` | {'int': 2197} |
| `chromeRendererMaxPssKb` | {'int': 2197} |
| `chromeRendererPssKb` | {'int': 2197} |
| `chromeRenderers` | {'int': 2197} |
| `chromeTabs` | {'int': 2197} |
| `chromeTabsProbedProfiles` | {'int': 2197} |
| `chromeUtilityPssKb` | {'int': 2197} |
| `desktopPssKb` | {'int': 2197} |
| `hostPssKb` | {'int': 2197} |
| `kind` | {'str': 2197} |
| `memAvailableKb` | {'int': 2197} |
| `memTotalKb` | {'int': 2197} |
| `otherPssKb` | {'int': 2197} |
| `processes` | {'int': 2197} |
| `pssFallbackProcesses` | {'int': 2197} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
