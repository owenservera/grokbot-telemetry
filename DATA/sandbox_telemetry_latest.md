# sandbox_telemetry_parse — 2026-12-02 07:14:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2665928 lines=5901
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5891 |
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
| `chromeBrowserPssKb` | {'int': 5891} |
| `chromeGpuPssKb` | {'int': 5891} |
| `chromeOtherPssKb` | {'int': 5891} |
| `chromeProcesses` | {'int': 5891} |
| `chromeProfiles` | {'int': 5891} |
| `chromeRendererMaxPssKb` | {'int': 5891} |
| `chromeRendererPssKb` | {'int': 5891} |
| `chromeRenderers` | {'int': 5891} |
| `chromeTabs` | {'int': 5891} |
| `chromeTabsProbedProfiles` | {'int': 5891} |
| `chromeUtilityPssKb` | {'int': 5891} |
| `desktopPssKb` | {'int': 5891} |
| `hostPssKb` | {'int': 5891} |
| `kind` | {'str': 5891} |
| `memAvailableKb` | {'int': 5891} |
| `memTotalKb` | {'int': 5891} |
| `otherPssKb` | {'int': 5891} |
| `processes` | {'int': 5891} |
| `pssFallbackProcesses` | {'int': 5891} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
