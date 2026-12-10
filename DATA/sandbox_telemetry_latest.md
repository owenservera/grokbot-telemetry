# sandbox_telemetry_parse — 2026-12-10 07:11:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3599287 lines=7969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7953 |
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
| `chromeBrowserPssKb` | {'int': 7953} |
| `chromeGpuPssKb` | {'int': 7953} |
| `chromeOtherPssKb` | {'int': 7953} |
| `chromeProcesses` | {'int': 7953} |
| `chromeProfiles` | {'int': 7953} |
| `chromeRendererMaxPssKb` | {'int': 7953} |
| `chromeRendererPssKb` | {'int': 7953} |
| `chromeRenderers` | {'int': 7953} |
| `chromeTabs` | {'int': 7953} |
| `chromeTabsProbedProfiles` | {'int': 7953} |
| `chromeUtilityPssKb` | {'int': 7953} |
| `desktopPssKb` | {'int': 7953} |
| `hostPssKb` | {'int': 7953} |
| `kind` | {'str': 7953} |
| `memAvailableKb` | {'int': 7953} |
| `memTotalKb` | {'int': 7953} |
| `otherPssKb` | {'int': 7953} |
| `processes` | {'int': 7953} |
| `pssFallbackProcesses` | {'int': 7953} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
