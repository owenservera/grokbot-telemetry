# sandbox_telemetry_parse — 2026-12-02 09:10:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2704808 lines=5987
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5977 |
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
| `chromeBrowserPssKb` | {'int': 5977} |
| `chromeGpuPssKb` | {'int': 5977} |
| `chromeOtherPssKb` | {'int': 5977} |
| `chromeProcesses` | {'int': 5977} |
| `chromeProfiles` | {'int': 5977} |
| `chromeRendererMaxPssKb` | {'int': 5977} |
| `chromeRendererPssKb` | {'int': 5977} |
| `chromeRenderers` | {'int': 5977} |
| `chromeTabs` | {'int': 5977} |
| `chromeTabsProbedProfiles` | {'int': 5977} |
| `chromeUtilityPssKb` | {'int': 5977} |
| `desktopPssKb` | {'int': 5977} |
| `hostPssKb` | {'int': 5977} |
| `kind` | {'str': 5977} |
| `memAvailableKb` | {'int': 5977} |
| `memTotalKb` | {'int': 5977} |
| `otherPssKb` | {'int': 5977} |
| `processes` | {'int': 5977} |
| `pssFallbackProcesses` | {'int': 5977} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
