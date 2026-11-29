# sandbox_telemetry_parse — 2026-11-29 01:31:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1150349 lines=2549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2541 |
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
| `chromeBrowserPssKb` | {'int': 2541} |
| `chromeGpuPssKb` | {'int': 2541} |
| `chromeOtherPssKb` | {'int': 2541} |
| `chromeProcesses` | {'int': 2541} |
| `chromeProfiles` | {'int': 2541} |
| `chromeRendererMaxPssKb` | {'int': 2541} |
| `chromeRendererPssKb` | {'int': 2541} |
| `chromeRenderers` | {'int': 2541} |
| `chromeTabs` | {'int': 2541} |
| `chromeTabsProbedProfiles` | {'int': 2541} |
| `chromeUtilityPssKb` | {'int': 2541} |
| `desktopPssKb` | {'int': 2541} |
| `hostPssKb` | {'int': 2541} |
| `kind` | {'str': 2541} |
| `memAvailableKb` | {'int': 2541} |
| `memTotalKb` | {'int': 2541} |
| `otherPssKb` | {'int': 2541} |
| `processes` | {'int': 2541} |
| `pssFallbackProcesses` | {'int': 2541} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
