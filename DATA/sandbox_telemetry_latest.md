# sandbox_telemetry_parse — 2026-11-30 10:16:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1813232 lines=4014
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4006 |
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
| `chromeBrowserPssKb` | {'int': 4006} |
| `chromeGpuPssKb` | {'int': 4006} |
| `chromeOtherPssKb` | {'int': 4006} |
| `chromeProcesses` | {'int': 4006} |
| `chromeProfiles` | {'int': 4006} |
| `chromeRendererMaxPssKb` | {'int': 4006} |
| `chromeRendererPssKb` | {'int': 4006} |
| `chromeRenderers` | {'int': 4006} |
| `chromeTabs` | {'int': 4006} |
| `chromeTabsProbedProfiles` | {'int': 4006} |
| `chromeUtilityPssKb` | {'int': 4006} |
| `desktopPssKb` | {'int': 4006} |
| `hostPssKb` | {'int': 4006} |
| `kind` | {'str': 4006} |
| `memAvailableKb` | {'int': 4006} |
| `memTotalKb` | {'int': 4006} |
| `otherPssKb` | {'int': 4006} |
| `processes` | {'int': 4006} |
| `pssFallbackProcesses` | {'int': 4006} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
