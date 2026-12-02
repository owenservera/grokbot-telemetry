# sandbox_telemetry_parse — 2026-12-02 05:06:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2625220 lines=5811
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5801 |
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
| `chromeBrowserPssKb` | {'int': 5801} |
| `chromeGpuPssKb` | {'int': 5801} |
| `chromeOtherPssKb` | {'int': 5801} |
| `chromeProcesses` | {'int': 5801} |
| `chromeProfiles` | {'int': 5801} |
| `chromeRendererMaxPssKb` | {'int': 5801} |
| `chromeRendererPssKb` | {'int': 5801} |
| `chromeRenderers` | {'int': 5801} |
| `chromeTabs` | {'int': 5801} |
| `chromeTabsProbedProfiles` | {'int': 5801} |
| `chromeUtilityPssKb` | {'int': 5801} |
| `desktopPssKb` | {'int': 5801} |
| `hostPssKb` | {'int': 5801} |
| `kind` | {'str': 5801} |
| `memAvailableKb` | {'int': 5801} |
| `memTotalKb` | {'int': 5801} |
| `otherPssKb` | {'int': 5801} |
| `processes` | {'int': 5801} |
| `pssFallbackProcesses` | {'int': 5801} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
