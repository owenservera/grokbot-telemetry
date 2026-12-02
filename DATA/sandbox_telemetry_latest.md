# sandbox_telemetry_parse — 2026-12-02 10:11:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2726062 lines=6034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6024 |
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
| `chromeBrowserPssKb` | {'int': 6024} |
| `chromeGpuPssKb` | {'int': 6024} |
| `chromeOtherPssKb` | {'int': 6024} |
| `chromeProcesses` | {'int': 6024} |
| `chromeProfiles` | {'int': 6024} |
| `chromeRendererMaxPssKb` | {'int': 6024} |
| `chromeRendererPssKb` | {'int': 6024} |
| `chromeRenderers` | {'int': 6024} |
| `chromeTabs` | {'int': 6024} |
| `chromeTabsProbedProfiles` | {'int': 6024} |
| `chromeUtilityPssKb` | {'int': 6024} |
| `desktopPssKb` | {'int': 6024} |
| `hostPssKb` | {'int': 6024} |
| `kind` | {'str': 6024} |
| `memAvailableKb` | {'int': 6024} |
| `memTotalKb` | {'int': 6024} |
| `otherPssKb` | {'int': 6024} |
| `processes` | {'int': 6024} |
| `pssFallbackProcesses` | {'int': 6024} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
