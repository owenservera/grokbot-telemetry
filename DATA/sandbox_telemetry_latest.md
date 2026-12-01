# sandbox_telemetry_parse — 2026-12-01 12:37:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2318010 lines=5130
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5122 |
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
| `chromeBrowserPssKb` | {'int': 5122} |
| `chromeGpuPssKb` | {'int': 5122} |
| `chromeOtherPssKb` | {'int': 5122} |
| `chromeProcesses` | {'int': 5122} |
| `chromeProfiles` | {'int': 5122} |
| `chromeRendererMaxPssKb` | {'int': 5122} |
| `chromeRendererPssKb` | {'int': 5122} |
| `chromeRenderers` | {'int': 5122} |
| `chromeTabs` | {'int': 5122} |
| `chromeTabsProbedProfiles` | {'int': 5122} |
| `chromeUtilityPssKb` | {'int': 5122} |
| `desktopPssKb` | {'int': 5122} |
| `hostPssKb` | {'int': 5122} |
| `kind` | {'str': 5122} |
| `memAvailableKb` | {'int': 5122} |
| `memTotalKb` | {'int': 5122} |
| `otherPssKb` | {'int': 5122} |
| `processes` | {'int': 5122} |
| `pssFallbackProcesses` | {'int': 5122} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
