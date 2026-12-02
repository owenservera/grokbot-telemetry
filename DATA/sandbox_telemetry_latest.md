# sandbox_telemetry_parse — 2026-12-02 10:21:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2730591 lines=6044
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6034 |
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
| `chromeBrowserPssKb` | {'int': 6034} |
| `chromeGpuPssKb` | {'int': 6034} |
| `chromeOtherPssKb` | {'int': 6034} |
| `chromeProcesses` | {'int': 6034} |
| `chromeProfiles` | {'int': 6034} |
| `chromeRendererMaxPssKb` | {'int': 6034} |
| `chromeRendererPssKb` | {'int': 6034} |
| `chromeRenderers` | {'int': 6034} |
| `chromeTabs` | {'int': 6034} |
| `chromeTabsProbedProfiles` | {'int': 6034} |
| `chromeUtilityPssKb` | {'int': 6034} |
| `desktopPssKb` | {'int': 6034} |
| `hostPssKb` | {'int': 6034} |
| `kind` | {'str': 6034} |
| `memAvailableKb` | {'int': 6034} |
| `memTotalKb` | {'int': 6034} |
| `otherPssKb` | {'int': 6034} |
| `processes` | {'int': 6034} |
| `pssFallbackProcesses` | {'int': 6034} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
