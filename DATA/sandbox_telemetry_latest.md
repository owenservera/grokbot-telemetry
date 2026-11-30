# sandbox_telemetry_parse — 2026-11-30 19:41:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2004209 lines=4436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4428 |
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
| `chromeBrowserPssKb` | {'int': 4428} |
| `chromeGpuPssKb` | {'int': 4428} |
| `chromeOtherPssKb` | {'int': 4428} |
| `chromeProcesses` | {'int': 4428} |
| `chromeProfiles` | {'int': 4428} |
| `chromeRendererMaxPssKb` | {'int': 4428} |
| `chromeRendererPssKb` | {'int': 4428} |
| `chromeRenderers` | {'int': 4428} |
| `chromeTabs` | {'int': 4428} |
| `chromeTabsProbedProfiles` | {'int': 4428} |
| `chromeUtilityPssKb` | {'int': 4428} |
| `desktopPssKb` | {'int': 4428} |
| `hostPssKb` | {'int': 4428} |
| `kind` | {'str': 4428} |
| `memAvailableKb` | {'int': 4428} |
| `memTotalKb` | {'int': 4428} |
| `otherPssKb` | {'int': 4428} |
| `processes` | {'int': 4428} |
| `pssFallbackProcesses` | {'int': 4428} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
