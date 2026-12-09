# sandbox_telemetry_parse — 2026-12-09 22:51:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3423788 lines=7581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7565 |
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
| `chromeBrowserPssKb` | {'int': 7565} |
| `chromeGpuPssKb` | {'int': 7565} |
| `chromeOtherPssKb` | {'int': 7565} |
| `chromeProcesses` | {'int': 7565} |
| `chromeProfiles` | {'int': 7565} |
| `chromeRendererMaxPssKb` | {'int': 7565} |
| `chromeRendererPssKb` | {'int': 7565} |
| `chromeRenderers` | {'int': 7565} |
| `chromeTabs` | {'int': 7565} |
| `chromeTabsProbedProfiles` | {'int': 7565} |
| `chromeUtilityPssKb` | {'int': 7565} |
| `desktopPssKb` | {'int': 7565} |
| `hostPssKb` | {'int': 7565} |
| `kind` | {'str': 7565} |
| `memAvailableKb` | {'int': 7565} |
| `memTotalKb` | {'int': 7565} |
| `otherPssKb` | {'int': 7565} |
| `processes` | {'int': 7565} |
| `pssFallbackProcesses` | {'int': 7565} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
