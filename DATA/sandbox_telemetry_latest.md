# sandbox_telemetry_parse — 2026-12-09 18:33:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3343191 lines=7403
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7387 |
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
| `chromeBrowserPssKb` | {'int': 7387} |
| `chromeGpuPssKb` | {'int': 7387} |
| `chromeOtherPssKb` | {'int': 7387} |
| `chromeProcesses` | {'int': 7387} |
| `chromeProfiles` | {'int': 7387} |
| `chromeRendererMaxPssKb` | {'int': 7387} |
| `chromeRendererPssKb` | {'int': 7387} |
| `chromeRenderers` | {'int': 7387} |
| `chromeTabs` | {'int': 7387} |
| `chromeTabsProbedProfiles` | {'int': 7387} |
| `chromeUtilityPssKb` | {'int': 7387} |
| `desktopPssKb` | {'int': 7387} |
| `hostPssKb` | {'int': 7387} |
| `kind` | {'str': 7387} |
| `memAvailableKb` | {'int': 7387} |
| `memTotalKb` | {'int': 7387} |
| `otherPssKb` | {'int': 7387} |
| `processes` | {'int': 7387} |
| `pssFallbackProcesses` | {'int': 7387} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
