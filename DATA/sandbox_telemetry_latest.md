# sandbox_telemetry_parse — 2026-12-02 06:18:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2649201 lines=5864
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5854 |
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
| `chromeBrowserPssKb` | {'int': 5854} |
| `chromeGpuPssKb` | {'int': 5854} |
| `chromeOtherPssKb` | {'int': 5854} |
| `chromeProcesses` | {'int': 5854} |
| `chromeProfiles` | {'int': 5854} |
| `chromeRendererMaxPssKb` | {'int': 5854} |
| `chromeRendererPssKb` | {'int': 5854} |
| `chromeRenderers` | {'int': 5854} |
| `chromeTabs` | {'int': 5854} |
| `chromeTabsProbedProfiles` | {'int': 5854} |
| `chromeUtilityPssKb` | {'int': 5854} |
| `desktopPssKb` | {'int': 5854} |
| `hostPssKb` | {'int': 5854} |
| `kind` | {'str': 5854} |
| `memAvailableKb` | {'int': 5854} |
| `memTotalKb` | {'int': 5854} |
| `otherPssKb` | {'int': 5854} |
| `processes` | {'int': 5854} |
| `pssFallbackProcesses` | {'int': 5854} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
