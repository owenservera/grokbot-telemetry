# sandbox_telemetry_parse — 2026-12-11 00:50:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3959495 lines=8766
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8748 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8748} |
| `chromeGpuPssKb` | {'int': 8748} |
| `chromeOtherPssKb` | {'int': 8748} |
| `chromeProcesses` | {'int': 8748} |
| `chromeProfiles` | {'int': 8748} |
| `chromeRendererMaxPssKb` | {'int': 8748} |
| `chromeRendererPssKb` | {'int': 8748} |
| `chromeRenderers` | {'int': 8748} |
| `chromeTabs` | {'int': 8748} |
| `chromeTabsProbedProfiles` | {'int': 8748} |
| `chromeUtilityPssKb` | {'int': 8748} |
| `desktopPssKb` | {'int': 8748} |
| `hostPssKb` | {'int': 8748} |
| `kind` | {'str': 8748} |
| `memAvailableKb` | {'int': 8748} |
| `memTotalKb` | {'int': 8748} |
| `otherPssKb` | {'int': 8748} |
| `processes` | {'int': 8748} |
| `pssFallbackProcesses` | {'int': 8748} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
