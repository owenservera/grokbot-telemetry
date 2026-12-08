# sandbox_telemetry_parse — 2026-12-08 09:53:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2697324 lines=5972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5960 |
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
| `chromeBrowserPssKb` | {'int': 5960} |
| `chromeGpuPssKb` | {'int': 5960} |
| `chromeOtherPssKb` | {'int': 5960} |
| `chromeProcesses` | {'int': 5960} |
| `chromeProfiles` | {'int': 5960} |
| `chromeRendererMaxPssKb` | {'int': 5960} |
| `chromeRendererPssKb` | {'int': 5960} |
| `chromeRenderers` | {'int': 5960} |
| `chromeTabs` | {'int': 5960} |
| `chromeTabsProbedProfiles` | {'int': 5960} |
| `chromeUtilityPssKb` | {'int': 5960} |
| `desktopPssKb` | {'int': 5960} |
| `hostPssKb` | {'int': 5960} |
| `kind` | {'str': 5960} |
| `memAvailableKb` | {'int': 5960} |
| `memTotalKb` | {'int': 5960} |
| `otherPssKb` | {'int': 5960} |
| `processes` | {'int': 5960} |
| `pssFallbackProcesses` | {'int': 5960} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
