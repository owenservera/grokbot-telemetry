# sandbox_telemetry_parse — 2026-12-10 06:51:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3592493 lines=7954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7938 |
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
| `chromeBrowserPssKb` | {'int': 7938} |
| `chromeGpuPssKb` | {'int': 7938} |
| `chromeOtherPssKb` | {'int': 7938} |
| `chromeProcesses` | {'int': 7938} |
| `chromeProfiles` | {'int': 7938} |
| `chromeRendererMaxPssKb` | {'int': 7938} |
| `chromeRendererPssKb` | {'int': 7938} |
| `chromeRenderers` | {'int': 7938} |
| `chromeTabs` | {'int': 7938} |
| `chromeTabsProbedProfiles` | {'int': 7938} |
| `chromeUtilityPssKb` | {'int': 7938} |
| `desktopPssKb` | {'int': 7938} |
| `hostPssKb` | {'int': 7938} |
| `kind` | {'str': 7938} |
| `memAvailableKb` | {'int': 7938} |
| `memTotalKb` | {'int': 7938} |
| `otherPssKb` | {'int': 7938} |
| `processes` | {'int': 7938} |
| `pssFallbackProcesses` | {'int': 7938} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
