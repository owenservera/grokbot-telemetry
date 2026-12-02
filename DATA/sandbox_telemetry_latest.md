# sandbox_telemetry_parse — 2026-12-02 12:49:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2774001 lines=6140
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6130 |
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
| `chromeBrowserPssKb` | {'int': 6130} |
| `chromeGpuPssKb` | {'int': 6130} |
| `chromeOtherPssKb` | {'int': 6130} |
| `chromeProcesses` | {'int': 6130} |
| `chromeProfiles` | {'int': 6130} |
| `chromeRendererMaxPssKb` | {'int': 6130} |
| `chromeRendererPssKb` | {'int': 6130} |
| `chromeRenderers` | {'int': 6130} |
| `chromeTabs` | {'int': 6130} |
| `chromeTabsProbedProfiles` | {'int': 6130} |
| `chromeUtilityPssKb` | {'int': 6130} |
| `desktopPssKb` | {'int': 6130} |
| `hostPssKb` | {'int': 6130} |
| `kind` | {'str': 6130} |
| `memAvailableKb` | {'int': 6130} |
| `memTotalKb` | {'int': 6130} |
| `otherPssKb` | {'int': 6130} |
| `processes` | {'int': 6130} |
| `pssFallbackProcesses` | {'int': 6130} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
