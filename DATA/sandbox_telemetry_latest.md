# sandbox_telemetry_parse — 2026-12-10 09:55:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3655899 lines=8094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8078 |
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
| `chromeBrowserPssKb` | {'int': 8078} |
| `chromeGpuPssKb` | {'int': 8078} |
| `chromeOtherPssKb` | {'int': 8078} |
| `chromeProcesses` | {'int': 8078} |
| `chromeProfiles` | {'int': 8078} |
| `chromeRendererMaxPssKb` | {'int': 8078} |
| `chromeRendererPssKb` | {'int': 8078} |
| `chromeRenderers` | {'int': 8078} |
| `chromeTabs` | {'int': 8078} |
| `chromeTabsProbedProfiles` | {'int': 8078} |
| `chromeUtilityPssKb` | {'int': 8078} |
| `desktopPssKb` | {'int': 8078} |
| `hostPssKb` | {'int': 8078} |
| `kind` | {'str': 8078} |
| `memAvailableKb` | {'int': 8078} |
| `memTotalKb` | {'int': 8078} |
| `otherPssKb` | {'int': 8078} |
| `processes` | {'int': 8078} |
| `pssFallbackProcesses` | {'int': 8078} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
