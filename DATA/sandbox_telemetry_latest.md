# sandbox_telemetry_parse — 2026-11-29 17:46:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1497431 lines=3316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3308 |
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
| `chromeBrowserPssKb` | {'int': 3308} |
| `chromeGpuPssKb` | {'int': 3308} |
| `chromeOtherPssKb` | {'int': 3308} |
| `chromeProcesses` | {'int': 3308} |
| `chromeProfiles` | {'int': 3308} |
| `chromeRendererMaxPssKb` | {'int': 3308} |
| `chromeRendererPssKb` | {'int': 3308} |
| `chromeRenderers` | {'int': 3308} |
| `chromeTabs` | {'int': 3308} |
| `chromeTabsProbedProfiles` | {'int': 3308} |
| `chromeUtilityPssKb` | {'int': 3308} |
| `desktopPssKb` | {'int': 3308} |
| `hostPssKb` | {'int': 3308} |
| `kind` | {'str': 3308} |
| `memAvailableKb` | {'int': 3308} |
| `memTotalKb` | {'int': 3308} |
| `otherPssKb` | {'int': 3308} |
| `processes` | {'int': 3308} |
| `pssFallbackProcesses` | {'int': 3308} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
