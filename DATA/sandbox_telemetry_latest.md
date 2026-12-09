# sandbox_telemetry_parse — 2026-12-09 08:44:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3146646 lines=6967
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6953 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6953} |
| `chromeGpuPssKb` | {'int': 6953} |
| `chromeOtherPssKb` | {'int': 6953} |
| `chromeProcesses` | {'int': 6953} |
| `chromeProfiles` | {'int': 6953} |
| `chromeRendererMaxPssKb` | {'int': 6953} |
| `chromeRendererPssKb` | {'int': 6953} |
| `chromeRenderers` | {'int': 6953} |
| `chromeTabs` | {'int': 6953} |
| `chromeTabsProbedProfiles` | {'int': 6953} |
| `chromeUtilityPssKb` | {'int': 6953} |
| `desktopPssKb` | {'int': 6953} |
| `hostPssKb` | {'int': 6953} |
| `kind` | {'str': 6953} |
| `memAvailableKb` | {'int': 6953} |
| `memTotalKb` | {'int': 6953} |
| `otherPssKb` | {'int': 6953} |
| `processes` | {'int': 6953} |
| `pssFallbackProcesses` | {'int': 6953} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
