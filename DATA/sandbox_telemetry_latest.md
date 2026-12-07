# sandbox_telemetry_parse — 2026-12-07 13:22:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2276741 lines=5043
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5031 |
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
| `chromeBrowserPssKb` | {'int': 5031} |
| `chromeGpuPssKb` | {'int': 5031} |
| `chromeOtherPssKb` | {'int': 5031} |
| `chromeProcesses` | {'int': 5031} |
| `chromeProfiles` | {'int': 5031} |
| `chromeRendererMaxPssKb` | {'int': 5031} |
| `chromeRendererPssKb` | {'int': 5031} |
| `chromeRenderers` | {'int': 5031} |
| `chromeTabs` | {'int': 5031} |
| `chromeTabsProbedProfiles` | {'int': 5031} |
| `chromeUtilityPssKb` | {'int': 5031} |
| `desktopPssKb` | {'int': 5031} |
| `hostPssKb` | {'int': 5031} |
| `kind` | {'str': 5031} |
| `memAvailableKb` | {'int': 5031} |
| `memTotalKb` | {'int': 5031} |
| `otherPssKb` | {'int': 5031} |
| `processes` | {'int': 5031} |
| `pssFallbackProcesses` | {'int': 5031} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
