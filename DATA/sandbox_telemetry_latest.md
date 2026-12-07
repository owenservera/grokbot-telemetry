# sandbox_telemetry_parse — 2026-12-07 08:31:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2163957 lines=4794
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4782 |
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
| `chromeBrowserPssKb` | {'int': 4782} |
| `chromeGpuPssKb` | {'int': 4782} |
| `chromeOtherPssKb` | {'int': 4782} |
| `chromeProcesses` | {'int': 4782} |
| `chromeProfiles` | {'int': 4782} |
| `chromeRendererMaxPssKb` | {'int': 4782} |
| `chromeRendererPssKb` | {'int': 4782} |
| `chromeRenderers` | {'int': 4782} |
| `chromeTabs` | {'int': 4782} |
| `chromeTabsProbedProfiles` | {'int': 4782} |
| `chromeUtilityPssKb` | {'int': 4782} |
| `desktopPssKb` | {'int': 4782} |
| `hostPssKb` | {'int': 4782} |
| `kind` | {'str': 4782} |
| `memAvailableKb` | {'int': 4782} |
| `memTotalKb` | {'int': 4782} |
| `otherPssKb` | {'int': 4782} |
| `processes` | {'int': 4782} |
| `pssFallbackProcesses` | {'int': 4782} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
