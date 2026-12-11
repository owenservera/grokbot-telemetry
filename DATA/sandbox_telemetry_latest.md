# sandbox_telemetry_parse — 2026-12-11 01:46:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3976708 lines=8804
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8786 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8786} |
| `chromeGpuPssKb` | {'int': 8786} |
| `chromeOtherPssKb` | {'int': 8786} |
| `chromeProcesses` | {'int': 8786} |
| `chromeProfiles` | {'int': 8786} |
| `chromeRendererMaxPssKb` | {'int': 8786} |
| `chromeRendererPssKb` | {'int': 8786} |
| `chromeRenderers` | {'int': 8786} |
| `chromeTabs` | {'int': 8786} |
| `chromeTabsProbedProfiles` | {'int': 8786} |
| `chromeUtilityPssKb` | {'int': 8786} |
| `desktopPssKb` | {'int': 8786} |
| `hostPssKb` | {'int': 8786} |
| `kind` | {'str': 8786} |
| `memAvailableKb` | {'int': 8786} |
| `memTotalKb` | {'int': 8786} |
| `otherPssKb` | {'int': 8786} |
| `processes` | {'int': 8786} |
| `pssFallbackProcesses` | {'int': 8786} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
