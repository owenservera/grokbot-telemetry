# sandbox_telemetry_parse — 2026-12-01 14:24:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2352382 lines=5206
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5198 |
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
| `chromeBrowserPssKb` | {'int': 5198} |
| `chromeGpuPssKb` | {'int': 5198} |
| `chromeOtherPssKb` | {'int': 5198} |
| `chromeProcesses` | {'int': 5198} |
| `chromeProfiles` | {'int': 5198} |
| `chromeRendererMaxPssKb` | {'int': 5198} |
| `chromeRendererPssKb` | {'int': 5198} |
| `chromeRenderers` | {'int': 5198} |
| `chromeTabs` | {'int': 5198} |
| `chromeTabsProbedProfiles` | {'int': 5198} |
| `chromeUtilityPssKb` | {'int': 5198} |
| `desktopPssKb` | {'int': 5198} |
| `hostPssKb` | {'int': 5198} |
| `kind` | {'str': 5198} |
| `memAvailableKb` | {'int': 5198} |
| `memTotalKb` | {'int': 5198} |
| `otherPssKb` | {'int': 5198} |
| `processes` | {'int': 5198} |
| `pssFallbackProcesses` | {'int': 5198} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
