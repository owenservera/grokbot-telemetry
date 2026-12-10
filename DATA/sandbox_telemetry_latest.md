# sandbox_telemetry_parse — 2026-12-10 14:28:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3747389 lines=8296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8280 |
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
| `chromeBrowserPssKb` | {'int': 8280} |
| `chromeGpuPssKb` | {'int': 8280} |
| `chromeOtherPssKb` | {'int': 8280} |
| `chromeProcesses` | {'int': 8280} |
| `chromeProfiles` | {'int': 8280} |
| `chromeRendererMaxPssKb` | {'int': 8280} |
| `chromeRendererPssKb` | {'int': 8280} |
| `chromeRenderers` | {'int': 8280} |
| `chromeTabs` | {'int': 8280} |
| `chromeTabsProbedProfiles` | {'int': 8280} |
| `chromeUtilityPssKb` | {'int': 8280} |
| `desktopPssKb` | {'int': 8280} |
| `hostPssKb` | {'int': 8280} |
| `kind` | {'str': 8280} |
| `memAvailableKb` | {'int': 8280} |
| `memTotalKb` | {'int': 8280} |
| `otherPssKb` | {'int': 8280} |
| `processes` | {'int': 8280} |
| `pssFallbackProcesses` | {'int': 8280} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
