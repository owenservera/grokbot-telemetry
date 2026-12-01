# sandbox_telemetry_parse — 2026-12-01 20:14:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2455206 lines=5435
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5425 |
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
| `chromeBrowserPssKb` | {'int': 5425} |
| `chromeGpuPssKb` | {'int': 5425} |
| `chromeOtherPssKb` | {'int': 5425} |
| `chromeProcesses` | {'int': 5425} |
| `chromeProfiles` | {'int': 5425} |
| `chromeRendererMaxPssKb` | {'int': 5425} |
| `chromeRendererPssKb` | {'int': 5425} |
| `chromeRenderers` | {'int': 5425} |
| `chromeTabs` | {'int': 5425} |
| `chromeTabsProbedProfiles` | {'int': 5425} |
| `chromeUtilityPssKb` | {'int': 5425} |
| `desktopPssKb` | {'int': 5425} |
| `hostPssKb` | {'int': 5425} |
| `kind` | {'str': 5425} |
| `memAvailableKb` | {'int': 5425} |
| `memTotalKb` | {'int': 5425} |
| `otherPssKb` | {'int': 5425} |
| `processes` | {'int': 5425} |
| `pssFallbackProcesses` | {'int': 5425} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
