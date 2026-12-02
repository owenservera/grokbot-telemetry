# sandbox_telemetry_parse — 2026-12-02 01:15:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2547917 lines=5640
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5630 |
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
| `chromeBrowserPssKb` | {'int': 5630} |
| `chromeGpuPssKb` | {'int': 5630} |
| `chromeOtherPssKb` | {'int': 5630} |
| `chromeProcesses` | {'int': 5630} |
| `chromeProfiles` | {'int': 5630} |
| `chromeRendererMaxPssKb` | {'int': 5630} |
| `chromeRendererPssKb` | {'int': 5630} |
| `chromeRenderers` | {'int': 5630} |
| `chromeTabs` | {'int': 5630} |
| `chromeTabsProbedProfiles` | {'int': 5630} |
| `chromeUtilityPssKb` | {'int': 5630} |
| `desktopPssKb` | {'int': 5630} |
| `hostPssKb` | {'int': 5630} |
| `kind` | {'str': 5630} |
| `memAvailableKb` | {'int': 5630} |
| `memTotalKb` | {'int': 5630} |
| `otherPssKb` | {'int': 5630} |
| `processes` | {'int': 5630} |
| `pssFallbackProcesses` | {'int': 5630} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
