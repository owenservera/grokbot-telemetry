# sandbox_telemetry_parse — 2026-12-02 17:03:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=36975 lines=90
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 80 |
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
| `chromeBrowserPssKb` | {'int': 80} |
| `chromeGpuPssKb` | {'int': 80} |
| `chromeOtherPssKb` | {'int': 80} |
| `chromeProcesses` | {'int': 80} |
| `chromeProfiles` | {'int': 80} |
| `chromeRendererMaxPssKb` | {'int': 80} |
| `chromeRendererPssKb` | {'int': 80} |
| `chromeRenderers` | {'int': 80} |
| `chromeTabs` | {'int': 80} |
| `chromeTabsProbedProfiles` | {'int': 80} |
| `chromeUtilityPssKb` | {'int': 80} |
| `desktopPssKb` | {'int': 80} |
| `hostPssKb` | {'int': 80} |
| `kind` | {'str': 80} |
| `memAvailableKb` | {'int': 80} |
| `memTotalKb` | {'int': 80} |
| `otherPssKb` | {'int': 80} |
| `processes` | {'int': 80} |
| `pssFallbackProcesses` | {'int': 80} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
