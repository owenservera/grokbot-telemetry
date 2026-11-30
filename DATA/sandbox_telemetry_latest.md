# sandbox_telemetry_parse — 2026-11-30 09:14:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1792873 lines=3969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3961 |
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
| `chromeBrowserPssKb` | {'int': 3961} |
| `chromeGpuPssKb` | {'int': 3961} |
| `chromeOtherPssKb` | {'int': 3961} |
| `chromeProcesses` | {'int': 3961} |
| `chromeProfiles` | {'int': 3961} |
| `chromeRendererMaxPssKb` | {'int': 3961} |
| `chromeRendererPssKb` | {'int': 3961} |
| `chromeRenderers` | {'int': 3961} |
| `chromeTabs` | {'int': 3961} |
| `chromeTabsProbedProfiles` | {'int': 3961} |
| `chromeUtilityPssKb` | {'int': 3961} |
| `desktopPssKb` | {'int': 3961} |
| `hostPssKb` | {'int': 3961} |
| `kind` | {'str': 3961} |
| `memAvailableKb` | {'int': 3961} |
| `memTotalKb` | {'int': 3961} |
| `otherPssKb` | {'int': 3961} |
| `processes` | {'int': 3961} |
| `pssFallbackProcesses` | {'int': 3961} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
