# sandbox_telemetry_parse — 2026-12-03 06:27:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=305203 lines=683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 673 |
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
| `chromeBrowserPssKb` | {'int': 673} |
| `chromeGpuPssKb` | {'int': 673} |
| `chromeOtherPssKb` | {'int': 673} |
| `chromeProcesses` | {'int': 673} |
| `chromeProfiles` | {'int': 673} |
| `chromeRendererMaxPssKb` | {'int': 673} |
| `chromeRendererPssKb` | {'int': 673} |
| `chromeRenderers` | {'int': 673} |
| `chromeTabs` | {'int': 673} |
| `chromeTabsProbedProfiles` | {'int': 673} |
| `chromeUtilityPssKb` | {'int': 673} |
| `desktopPssKb` | {'int': 673} |
| `hostPssKb` | {'int': 673} |
| `kind` | {'str': 673} |
| `memAvailableKb` | {'int': 673} |
| `memTotalKb` | {'int': 673} |
| `otherPssKb` | {'int': 673} |
| `processes` | {'int': 673} |
| `pssFallbackProcesses` | {'int': 673} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
