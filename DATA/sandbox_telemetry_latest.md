# sandbox_telemetry_parse — 2026-12-10 08:04:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3617856 lines=8010
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7994 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7994} |
| `chromeGpuPssKb` | {'int': 7994} |
| `chromeOtherPssKb` | {'int': 7994} |
| `chromeProcesses` | {'int': 7994} |
| `chromeProfiles` | {'int': 7994} |
| `chromeRendererMaxPssKb` | {'int': 7994} |
| `chromeRendererPssKb` | {'int': 7994} |
| `chromeRenderers` | {'int': 7994} |
| `chromeTabs` | {'int': 7994} |
| `chromeTabsProbedProfiles` | {'int': 7994} |
| `chromeUtilityPssKb` | {'int': 7994} |
| `desktopPssKb` | {'int': 7994} |
| `hostPssKb` | {'int': 7994} |
| `kind` | {'str': 7994} |
| `memAvailableKb` | {'int': 7994} |
| `memTotalKb` | {'int': 7994} |
| `otherPssKb` | {'int': 7994} |
| `processes` | {'int': 7994} |
| `pssFallbackProcesses` | {'int': 7994} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
