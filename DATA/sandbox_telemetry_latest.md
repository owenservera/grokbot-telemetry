# sandbox_telemetry_parse — 2026-12-07 03:20:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2058911 lines=4562
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4550 |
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
| `chromeBrowserPssKb` | {'int': 4550} |
| `chromeGpuPssKb` | {'int': 4550} |
| `chromeOtherPssKb` | {'int': 4550} |
| `chromeProcesses` | {'int': 4550} |
| `chromeProfiles` | {'int': 4550} |
| `chromeRendererMaxPssKb` | {'int': 4550} |
| `chromeRendererPssKb` | {'int': 4550} |
| `chromeRenderers` | {'int': 4550} |
| `chromeTabs` | {'int': 4550} |
| `chromeTabsProbedProfiles` | {'int': 4550} |
| `chromeUtilityPssKb` | {'int': 4550} |
| `desktopPssKb` | {'int': 4550} |
| `hostPssKb` | {'int': 4550} |
| `kind` | {'str': 4550} |
| `memAvailableKb` | {'int': 4550} |
| `memTotalKb` | {'int': 4550} |
| `otherPssKb` | {'int': 4550} |
| `processes` | {'int': 4550} |
| `pssFallbackProcesses` | {'int': 4550} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
