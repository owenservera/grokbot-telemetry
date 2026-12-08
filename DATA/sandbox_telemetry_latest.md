# sandbox_telemetry_parse — 2026-12-08 04:31:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2586468 lines=5727
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5715 |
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
| `chromeBrowserPssKb` | {'int': 5715} |
| `chromeGpuPssKb` | {'int': 5715} |
| `chromeOtherPssKb` | {'int': 5715} |
| `chromeProcesses` | {'int': 5715} |
| `chromeProfiles` | {'int': 5715} |
| `chromeRendererMaxPssKb` | {'int': 5715} |
| `chromeRendererPssKb` | {'int': 5715} |
| `chromeRenderers` | {'int': 5715} |
| `chromeTabs` | {'int': 5715} |
| `chromeTabsProbedProfiles` | {'int': 5715} |
| `chromeUtilityPssKb` | {'int': 5715} |
| `desktopPssKb` | {'int': 5715} |
| `hostPssKb` | {'int': 5715} |
| `kind` | {'str': 5715} |
| `memAvailableKb` | {'int': 5715} |
| `memTotalKb` | {'int': 5715} |
| `otherPssKb` | {'int': 5715} |
| `processes` | {'int': 5715} |
| `pssFallbackProcesses` | {'int': 5715} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
