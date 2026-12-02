# sandbox_telemetry_parse — 2026-12-02 06:43:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2655077 lines=5877
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5867 |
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
| `chromeBrowserPssKb` | {'int': 5867} |
| `chromeGpuPssKb` | {'int': 5867} |
| `chromeOtherPssKb` | {'int': 5867} |
| `chromeProcesses` | {'int': 5867} |
| `chromeProfiles` | {'int': 5867} |
| `chromeRendererMaxPssKb` | {'int': 5867} |
| `chromeRendererPssKb` | {'int': 5867} |
| `chromeRenderers` | {'int': 5867} |
| `chromeTabs` | {'int': 5867} |
| `chromeTabsProbedProfiles` | {'int': 5867} |
| `chromeUtilityPssKb` | {'int': 5867} |
| `desktopPssKb` | {'int': 5867} |
| `hostPssKb` | {'int': 5867} |
| `kind` | {'str': 5867} |
| `memAvailableKb` | {'int': 5867} |
| `memTotalKb` | {'int': 5867} |
| `otherPssKb` | {'int': 5867} |
| `processes` | {'int': 5867} |
| `pssFallbackProcesses` | {'int': 5867} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
