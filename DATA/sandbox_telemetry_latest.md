# sandbox_telemetry_parse — 2026-12-02 05:13:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2626576 lines=5814
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5804 |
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
| `chromeBrowserPssKb` | {'int': 5804} |
| `chromeGpuPssKb` | {'int': 5804} |
| `chromeOtherPssKb` | {'int': 5804} |
| `chromeProcesses` | {'int': 5804} |
| `chromeProfiles` | {'int': 5804} |
| `chromeRendererMaxPssKb` | {'int': 5804} |
| `chromeRendererPssKb` | {'int': 5804} |
| `chromeRenderers` | {'int': 5804} |
| `chromeTabs` | {'int': 5804} |
| `chromeTabsProbedProfiles` | {'int': 5804} |
| `chromeUtilityPssKb` | {'int': 5804} |
| `desktopPssKb` | {'int': 5804} |
| `hostPssKb` | {'int': 5804} |
| `kind` | {'str': 5804} |
| `memAvailableKb` | {'int': 5804} |
| `memTotalKb` | {'int': 5804} |
| `otherPssKb` | {'int': 5804} |
| `processes` | {'int': 5804} |
| `pssFallbackProcesses` | {'int': 5804} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
