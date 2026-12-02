# sandbox_telemetry_parse — 2026-12-02 12:12:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2760882 lines=6111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6101 |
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
| `chromeBrowserPssKb` | {'int': 6101} |
| `chromeGpuPssKb` | {'int': 6101} |
| `chromeOtherPssKb` | {'int': 6101} |
| `chromeProcesses` | {'int': 6101} |
| `chromeProfiles` | {'int': 6101} |
| `chromeRendererMaxPssKb` | {'int': 6101} |
| `chromeRendererPssKb` | {'int': 6101} |
| `chromeRenderers` | {'int': 6101} |
| `chromeTabs` | {'int': 6101} |
| `chromeTabsProbedProfiles` | {'int': 6101} |
| `chromeUtilityPssKb` | {'int': 6101} |
| `desktopPssKb` | {'int': 6101} |
| `hostPssKb` | {'int': 6101} |
| `kind` | {'str': 6101} |
| `memAvailableKb` | {'int': 6101} |
| `memTotalKb` | {'int': 6101} |
| `otherPssKb` | {'int': 6101} |
| `processes` | {'int': 6101} |
| `pssFallbackProcesses` | {'int': 6101} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
