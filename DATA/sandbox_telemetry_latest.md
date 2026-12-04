# sandbox_telemetry_parse — 2026-12-04 18:16:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1000030 lines=2221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2209 |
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
| `chromeBrowserPssKb` | {'int': 2209} |
| `chromeGpuPssKb` | {'int': 2209} |
| `chromeOtherPssKb` | {'int': 2209} |
| `chromeProcesses` | {'int': 2209} |
| `chromeProfiles` | {'int': 2209} |
| `chromeRendererMaxPssKb` | {'int': 2209} |
| `chromeRendererPssKb` | {'int': 2209} |
| `chromeRenderers` | {'int': 2209} |
| `chromeTabs` | {'int': 2209} |
| `chromeTabsProbedProfiles` | {'int': 2209} |
| `chromeUtilityPssKb` | {'int': 2209} |
| `desktopPssKb` | {'int': 2209} |
| `hostPssKb` | {'int': 2209} |
| `kind` | {'str': 2209} |
| `memAvailableKb` | {'int': 2209} |
| `memTotalKb` | {'int': 2209} |
| `otherPssKb` | {'int': 2209} |
| `processes` | {'int': 2209} |
| `pssFallbackProcesses` | {'int': 2209} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
