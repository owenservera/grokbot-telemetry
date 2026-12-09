# sandbox_telemetry_parse — 2026-12-09 23:08:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3428765 lines=7592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7576 |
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
| `chromeBrowserPssKb` | {'int': 7576} |
| `chromeGpuPssKb` | {'int': 7576} |
| `chromeOtherPssKb` | {'int': 7576} |
| `chromeProcesses` | {'int': 7576} |
| `chromeProfiles` | {'int': 7576} |
| `chromeRendererMaxPssKb` | {'int': 7576} |
| `chromeRendererPssKb` | {'int': 7576} |
| `chromeRenderers` | {'int': 7576} |
| `chromeTabs` | {'int': 7576} |
| `chromeTabsProbedProfiles` | {'int': 7576} |
| `chromeUtilityPssKb` | {'int': 7576} |
| `desktopPssKb` | {'int': 7576} |
| `hostPssKb` | {'int': 7576} |
| `kind` | {'str': 7576} |
| `memAvailableKb` | {'int': 7576} |
| `memTotalKb` | {'int': 7576} |
| `otherPssKb` | {'int': 7576} |
| `processes` | {'int': 7576} |
| `pssFallbackProcesses` | {'int': 7576} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
