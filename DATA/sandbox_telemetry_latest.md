# sandbox_telemetry_parse — 2026-12-02 07:33:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2671806 lines=5914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5904 |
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
| `chromeBrowserPssKb` | {'int': 5904} |
| `chromeGpuPssKb` | {'int': 5904} |
| `chromeOtherPssKb` | {'int': 5904} |
| `chromeProcesses` | {'int': 5904} |
| `chromeProfiles` | {'int': 5904} |
| `chromeRendererMaxPssKb` | {'int': 5904} |
| `chromeRendererPssKb` | {'int': 5904} |
| `chromeRenderers` | {'int': 5904} |
| `chromeTabs` | {'int': 5904} |
| `chromeTabsProbedProfiles` | {'int': 5904} |
| `chromeUtilityPssKb` | {'int': 5904} |
| `desktopPssKb` | {'int': 5904} |
| `hostPssKb` | {'int': 5904} |
| `kind` | {'str': 5904} |
| `memAvailableKb` | {'int': 5904} |
| `memTotalKb` | {'int': 5904} |
| `otherPssKb` | {'int': 5904} |
| `processes` | {'int': 5904} |
| `pssFallbackProcesses` | {'int': 5904} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
