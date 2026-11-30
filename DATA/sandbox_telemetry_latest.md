# sandbox_telemetry_parse — 2026-11-30 06:46:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1746734 lines=3867
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3859 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3859} |
| `chromeGpuPssKb` | {'int': 3859} |
| `chromeOtherPssKb` | {'int': 3859} |
| `chromeProcesses` | {'int': 3859} |
| `chromeProfiles` | {'int': 3859} |
| `chromeRendererMaxPssKb` | {'int': 3859} |
| `chromeRendererPssKb` | {'int': 3859} |
| `chromeRenderers` | {'int': 3859} |
| `chromeTabs` | {'int': 3859} |
| `chromeTabsProbedProfiles` | {'int': 3859} |
| `chromeUtilityPssKb` | {'int': 3859} |
| `desktopPssKb` | {'int': 3859} |
| `hostPssKb` | {'int': 3859} |
| `kind` | {'str': 3859} |
| `memAvailableKb` | {'int': 3859} |
| `memTotalKb` | {'int': 3859} |
| `otherPssKb` | {'int': 3859} |
| `processes` | {'int': 3859} |
| `pssFallbackProcesses` | {'int': 3859} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
