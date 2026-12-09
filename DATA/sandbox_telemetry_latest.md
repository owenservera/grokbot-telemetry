# sandbox_telemetry_parse — 2026-12-09 23:39:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3439617 lines=7616
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7600 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7600} |
| `chromeGpuPssKb` | {'int': 7600} |
| `chromeOtherPssKb` | {'int': 7600} |
| `chromeProcesses` | {'int': 7600} |
| `chromeProfiles` | {'int': 7600} |
| `chromeRendererMaxPssKb` | {'int': 7600} |
| `chromeRendererPssKb` | {'int': 7600} |
| `chromeRenderers` | {'int': 7600} |
| `chromeTabs` | {'int': 7600} |
| `chromeTabsProbedProfiles` | {'int': 7600} |
| `chromeUtilityPssKb` | {'int': 7600} |
| `desktopPssKb` | {'int': 7600} |
| `hostPssKb` | {'int': 7600} |
| `kind` | {'str': 7600} |
| `memAvailableKb` | {'int': 7600} |
| `memTotalKb` | {'int': 7600} |
| `otherPssKb` | {'int': 7600} |
| `processes` | {'int': 7600} |
| `pssFallbackProcesses` | {'int': 7600} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
