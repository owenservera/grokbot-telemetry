# sandbox_telemetry_parse — 2026-12-01 10:23:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2270984 lines=5026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5018 |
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
| `chromeBrowserPssKb` | {'int': 5018} |
| `chromeGpuPssKb` | {'int': 5018} |
| `chromeOtherPssKb` | {'int': 5018} |
| `chromeProcesses` | {'int': 5018} |
| `chromeProfiles` | {'int': 5018} |
| `chromeRendererMaxPssKb` | {'int': 5018} |
| `chromeRendererPssKb` | {'int': 5018} |
| `chromeRenderers` | {'int': 5018} |
| `chromeTabs` | {'int': 5018} |
| `chromeTabsProbedProfiles` | {'int': 5018} |
| `chromeUtilityPssKb` | {'int': 5018} |
| `desktopPssKb` | {'int': 5018} |
| `hostPssKb` | {'int': 5018} |
| `kind` | {'str': 5018} |
| `memAvailableKb` | {'int': 5018} |
| `memTotalKb` | {'int': 5018} |
| `otherPssKb` | {'int': 5018} |
| `processes` | {'int': 5018} |
| `pssFallbackProcesses` | {'int': 5018} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
