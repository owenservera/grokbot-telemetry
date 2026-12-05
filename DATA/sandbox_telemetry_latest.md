# sandbox_telemetry_parse — 2026-12-05 10:43:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1289854 lines=2862
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2850 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2850} |
| `chromeGpuPssKb` | {'int': 2850} |
| `chromeOtherPssKb` | {'int': 2850} |
| `chromeProcesses` | {'int': 2850} |
| `chromeProfiles` | {'int': 2850} |
| `chromeRendererMaxPssKb` | {'int': 2850} |
| `chromeRendererPssKb` | {'int': 2850} |
| `chromeRenderers` | {'int': 2850} |
| `chromeTabs` | {'int': 2850} |
| `chromeTabsProbedProfiles` | {'int': 2850} |
| `chromeUtilityPssKb` | {'int': 2850} |
| `desktopPssKb` | {'int': 2850} |
| `hostPssKb` | {'int': 2850} |
| `kind` | {'str': 2850} |
| `memAvailableKb` | {'int': 2850} |
| `memTotalKb` | {'int': 2850} |
| `otherPssKb` | {'int': 2850} |
| `processes` | {'int': 2850} |
| `pssFallbackProcesses` | {'int': 2850} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
