# sandbox_telemetry_parse — 2026-12-02 08:01:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2681302 lines=5935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5925 |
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
| `chromeBrowserPssKb` | {'int': 5925} |
| `chromeGpuPssKb` | {'int': 5925} |
| `chromeOtherPssKb` | {'int': 5925} |
| `chromeProcesses` | {'int': 5925} |
| `chromeProfiles` | {'int': 5925} |
| `chromeRendererMaxPssKb` | {'int': 5925} |
| `chromeRendererPssKb` | {'int': 5925} |
| `chromeRenderers` | {'int': 5925} |
| `chromeTabs` | {'int': 5925} |
| `chromeTabsProbedProfiles` | {'int': 5925} |
| `chromeUtilityPssKb` | {'int': 5925} |
| `desktopPssKb` | {'int': 5925} |
| `hostPssKb` | {'int': 5925} |
| `kind` | {'str': 5925} |
| `memAvailableKb` | {'int': 5925} |
| `memTotalKb` | {'int': 5925} |
| `otherPssKb` | {'int': 5925} |
| `processes` | {'int': 5925} |
| `pssFallbackProcesses` | {'int': 5925} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
