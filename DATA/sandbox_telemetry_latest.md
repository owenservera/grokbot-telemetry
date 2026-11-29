# sandbox_telemetry_parse — 2026-11-29 10:05:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1336772 lines=2961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2953 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2953} |
| `chromeGpuPssKb` | {'int': 2953} |
| `chromeOtherPssKb` | {'int': 2953} |
| `chromeProcesses` | {'int': 2953} |
| `chromeProfiles` | {'int': 2953} |
| `chromeRendererMaxPssKb` | {'int': 2953} |
| `chromeRendererPssKb` | {'int': 2953} |
| `chromeRenderers` | {'int': 2953} |
| `chromeTabs` | {'int': 2953} |
| `chromeTabsProbedProfiles` | {'int': 2953} |
| `chromeUtilityPssKb` | {'int': 2953} |
| `desktopPssKb` | {'int': 2953} |
| `hostPssKb` | {'int': 2953} |
| `kind` | {'str': 2953} |
| `memAvailableKb` | {'int': 2953} |
| `memTotalKb` | {'int': 2953} |
| `otherPssKb` | {'int': 2953} |
| `processes` | {'int': 2953} |
| `pssFallbackProcesses` | {'int': 2953} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
