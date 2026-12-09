# sandbox_telemetry_parse — 2026-12-10 00:03:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3446853 lines=7632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7616 |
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
| `chromeBrowserPssKb` | {'int': 7616} |
| `chromeGpuPssKb` | {'int': 7616} |
| `chromeOtherPssKb` | {'int': 7616} |
| `chromeProcesses` | {'int': 7616} |
| `chromeProfiles` | {'int': 7616} |
| `chromeRendererMaxPssKb` | {'int': 7616} |
| `chromeRendererPssKb` | {'int': 7616} |
| `chromeRenderers` | {'int': 7616} |
| `chromeTabs` | {'int': 7616} |
| `chromeTabsProbedProfiles` | {'int': 7616} |
| `chromeUtilityPssKb` | {'int': 7616} |
| `desktopPssKb` | {'int': 7616} |
| `hostPssKb` | {'int': 7616} |
| `kind` | {'str': 7616} |
| `memAvailableKb` | {'int': 7616} |
| `memTotalKb` | {'int': 7616} |
| `otherPssKb` | {'int': 7616} |
| `processes` | {'int': 7616} |
| `pssFallbackProcesses` | {'int': 7616} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
