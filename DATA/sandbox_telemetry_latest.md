# sandbox_telemetry_parse — 2026-12-10 13:47:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3731084 lines=8260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8244 |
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
| `chromeBrowserPssKb` | {'int': 8244} |
| `chromeGpuPssKb` | {'int': 8244} |
| `chromeOtherPssKb` | {'int': 8244} |
| `chromeProcesses` | {'int': 8244} |
| `chromeProfiles` | {'int': 8244} |
| `chromeRendererMaxPssKb` | {'int': 8244} |
| `chromeRendererPssKb` | {'int': 8244} |
| `chromeRenderers` | {'int': 8244} |
| `chromeTabs` | {'int': 8244} |
| `chromeTabsProbedProfiles` | {'int': 8244} |
| `chromeUtilityPssKb` | {'int': 8244} |
| `desktopPssKb` | {'int': 8244} |
| `hostPssKb` | {'int': 8244} |
| `kind` | {'str': 8244} |
| `memAvailableKb` | {'int': 8244} |
| `memTotalKb` | {'int': 8244} |
| `otherPssKb` | {'int': 8244} |
| `processes` | {'int': 8244} |
| `pssFallbackProcesses` | {'int': 8244} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
