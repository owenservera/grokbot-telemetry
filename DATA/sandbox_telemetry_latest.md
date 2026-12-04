# sandbox_telemetry_parse — 2026-12-04 21:02:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1050670 lines=2333
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2321 |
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
| `chromeBrowserPssKb` | {'int': 2321} |
| `chromeGpuPssKb` | {'int': 2321} |
| `chromeOtherPssKb` | {'int': 2321} |
| `chromeProcesses` | {'int': 2321} |
| `chromeProfiles` | {'int': 2321} |
| `chromeRendererMaxPssKb` | {'int': 2321} |
| `chromeRendererPssKb` | {'int': 2321} |
| `chromeRenderers` | {'int': 2321} |
| `chromeTabs` | {'int': 2321} |
| `chromeTabsProbedProfiles` | {'int': 2321} |
| `chromeUtilityPssKb` | {'int': 2321} |
| `desktopPssKb` | {'int': 2321} |
| `hostPssKb` | {'int': 2321} |
| `kind` | {'str': 2321} |
| `memAvailableKb` | {'int': 2321} |
| `memTotalKb` | {'int': 2321} |
| `otherPssKb` | {'int': 2321} |
| `processes` | {'int': 2321} |
| `pssFallbackProcesses` | {'int': 2321} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
