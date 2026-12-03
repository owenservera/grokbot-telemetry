# sandbox_telemetry_parse — 2026-12-03 02:52:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=236476 lines=531
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 521 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 521} |
| `chromeGpuPssKb` | {'int': 521} |
| `chromeOtherPssKb` | {'int': 521} |
| `chromeProcesses` | {'int': 521} |
| `chromeProfiles` | {'int': 521} |
| `chromeRendererMaxPssKb` | {'int': 521} |
| `chromeRendererPssKb` | {'int': 521} |
| `chromeRenderers` | {'int': 521} |
| `chromeTabs` | {'int': 521} |
| `chromeTabsProbedProfiles` | {'int': 521} |
| `chromeUtilityPssKb` | {'int': 521} |
| `desktopPssKb` | {'int': 521} |
| `hostPssKb` | {'int': 521} |
| `kind` | {'str': 521} |
| `memAvailableKb` | {'int': 521} |
| `memTotalKb` | {'int': 521} |
| `otherPssKb` | {'int': 521} |
| `processes` | {'int': 521} |
| `pssFallbackProcesses` | {'int': 521} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
