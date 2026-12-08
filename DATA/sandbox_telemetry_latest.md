# sandbox_telemetry_parse — 2026-12-08 04:28:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2585562 lines=5725
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5713 |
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
| `chromeBrowserPssKb` | {'int': 5713} |
| `chromeGpuPssKb` | {'int': 5713} |
| `chromeOtherPssKb` | {'int': 5713} |
| `chromeProcesses` | {'int': 5713} |
| `chromeProfiles` | {'int': 5713} |
| `chromeRendererMaxPssKb` | {'int': 5713} |
| `chromeRendererPssKb` | {'int': 5713} |
| `chromeRenderers` | {'int': 5713} |
| `chromeTabs` | {'int': 5713} |
| `chromeTabsProbedProfiles` | {'int': 5713} |
| `chromeUtilityPssKb` | {'int': 5713} |
| `desktopPssKb` | {'int': 5713} |
| `hostPssKb` | {'int': 5713} |
| `kind` | {'str': 5713} |
| `memAvailableKb` | {'int': 5713} |
| `memTotalKb` | {'int': 5713} |
| `otherPssKb` | {'int': 5713} |
| `processes` | {'int': 5713} |
| `pssFallbackProcesses` | {'int': 5713} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
