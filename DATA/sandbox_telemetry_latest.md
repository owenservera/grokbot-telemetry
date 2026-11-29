# sandbox_telemetry_parse — 2026-11-29 07:17:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1274349 lines=2823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2815 |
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
| `chromeBrowserPssKb` | {'int': 2815} |
| `chromeGpuPssKb` | {'int': 2815} |
| `chromeOtherPssKb` | {'int': 2815} |
| `chromeProcesses` | {'int': 2815} |
| `chromeProfiles` | {'int': 2815} |
| `chromeRendererMaxPssKb` | {'int': 2815} |
| `chromeRendererPssKb` | {'int': 2815} |
| `chromeRenderers` | {'int': 2815} |
| `chromeTabs` | {'int': 2815} |
| `chromeTabsProbedProfiles` | {'int': 2815} |
| `chromeUtilityPssKb` | {'int': 2815} |
| `desktopPssKb` | {'int': 2815} |
| `hostPssKb` | {'int': 2815} |
| `kind` | {'str': 2815} |
| `memAvailableKb` | {'int': 2815} |
| `memTotalKb` | {'int': 2815} |
| `otherPssKb` | {'int': 2815} |
| `processes` | {'int': 2815} |
| `pssFallbackProcesses` | {'int': 2815} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
