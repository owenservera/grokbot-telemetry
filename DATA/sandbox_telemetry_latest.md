# sandbox_telemetry_parse — 2026-12-01 08:30:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2234356 lines=4945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4937 |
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
| `chromeBrowserPssKb` | {'int': 4937} |
| `chromeGpuPssKb` | {'int': 4937} |
| `chromeOtherPssKb` | {'int': 4937} |
| `chromeProcesses` | {'int': 4937} |
| `chromeProfiles` | {'int': 4937} |
| `chromeRendererMaxPssKb` | {'int': 4937} |
| `chromeRendererPssKb` | {'int': 4937} |
| `chromeRenderers` | {'int': 4937} |
| `chromeTabs` | {'int': 4937} |
| `chromeTabsProbedProfiles` | {'int': 4937} |
| `chromeUtilityPssKb` | {'int': 4937} |
| `desktopPssKb` | {'int': 4937} |
| `hostPssKb` | {'int': 4937} |
| `kind` | {'str': 4937} |
| `memAvailableKb` | {'int': 4937} |
| `memTotalKb` | {'int': 4937} |
| `otherPssKb` | {'int': 4937} |
| `processes` | {'int': 4937} |
| `pssFallbackProcesses` | {'int': 4937} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
