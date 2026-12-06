# sandbox_telemetry_parse — 2026-12-06 07:49:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1674246 lines=3712
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3700 |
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
| `chromeBrowserPssKb` | {'int': 3700} |
| `chromeGpuPssKb` | {'int': 3700} |
| `chromeOtherPssKb` | {'int': 3700} |
| `chromeProcesses` | {'int': 3700} |
| `chromeProfiles` | {'int': 3700} |
| `chromeRendererMaxPssKb` | {'int': 3700} |
| `chromeRendererPssKb` | {'int': 3700} |
| `chromeRenderers` | {'int': 3700} |
| `chromeTabs` | {'int': 3700} |
| `chromeTabsProbedProfiles` | {'int': 3700} |
| `chromeUtilityPssKb` | {'int': 3700} |
| `desktopPssKb` | {'int': 3700} |
| `hostPssKb` | {'int': 3700} |
| `kind` | {'str': 3700} |
| `memAvailableKb` | {'int': 3700} |
| `memTotalKb` | {'int': 3700} |
| `otherPssKb` | {'int': 3700} |
| `processes` | {'int': 3700} |
| `pssFallbackProcesses` | {'int': 3700} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
