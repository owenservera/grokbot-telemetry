# sandbox_telemetry_parse — 2026-12-07 06:25:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2120469 lines=4698
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4686 |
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
| `chromeBrowserPssKb` | {'int': 4686} |
| `chromeGpuPssKb` | {'int': 4686} |
| `chromeOtherPssKb` | {'int': 4686} |
| `chromeProcesses` | {'int': 4686} |
| `chromeProfiles` | {'int': 4686} |
| `chromeRendererMaxPssKb` | {'int': 4686} |
| `chromeRendererPssKb` | {'int': 4686} |
| `chromeRenderers` | {'int': 4686} |
| `chromeTabs` | {'int': 4686} |
| `chromeTabsProbedProfiles` | {'int': 4686} |
| `chromeUtilityPssKb` | {'int': 4686} |
| `desktopPssKb` | {'int': 4686} |
| `hostPssKb` | {'int': 4686} |
| `kind` | {'str': 4686} |
| `memAvailableKb` | {'int': 4686} |
| `memTotalKb` | {'int': 4686} |
| `otherPssKb` | {'int': 4686} |
| `processes` | {'int': 4686} |
| `pssFallbackProcesses` | {'int': 4686} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
