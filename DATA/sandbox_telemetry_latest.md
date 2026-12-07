# sandbox_telemetry_parse — 2026-12-07 01:07:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2017242 lines=4470
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4458 |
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
| `chromeBrowserPssKb` | {'int': 4458} |
| `chromeGpuPssKb` | {'int': 4458} |
| `chromeOtherPssKb` | {'int': 4458} |
| `chromeProcesses` | {'int': 4458} |
| `chromeProfiles` | {'int': 4458} |
| `chromeRendererMaxPssKb` | {'int': 4458} |
| `chromeRendererPssKb` | {'int': 4458} |
| `chromeRenderers` | {'int': 4458} |
| `chromeTabs` | {'int': 4458} |
| `chromeTabsProbedProfiles` | {'int': 4458} |
| `chromeUtilityPssKb` | {'int': 4458} |
| `desktopPssKb` | {'int': 4458} |
| `hostPssKb` | {'int': 4458} |
| `kind` | {'str': 4458} |
| `memAvailableKb` | {'int': 4458} |
| `memTotalKb` | {'int': 4458} |
| `otherPssKb` | {'int': 4458} |
| `processes` | {'int': 4458} |
| `pssFallbackProcesses` | {'int': 4458} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
