# sandbox_telemetry_parse — 2026-12-10 13:49:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3732443 lines=8263
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8247 |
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
| `chromeBrowserPssKb` | {'int': 8247} |
| `chromeGpuPssKb` | {'int': 8247} |
| `chromeOtherPssKb` | {'int': 8247} |
| `chromeProcesses` | {'int': 8247} |
| `chromeProfiles` | {'int': 8247} |
| `chromeRendererMaxPssKb` | {'int': 8247} |
| `chromeRendererPssKb` | {'int': 8247} |
| `chromeRenderers` | {'int': 8247} |
| `chromeTabs` | {'int': 8247} |
| `chromeTabsProbedProfiles` | {'int': 8247} |
| `chromeUtilityPssKb` | {'int': 8247} |
| `desktopPssKb` | {'int': 8247} |
| `hostPssKb` | {'int': 8247} |
| `kind` | {'str': 8247} |
| `memAvailableKb` | {'int': 8247} |
| `memTotalKb` | {'int': 8247} |
| `otherPssKb` | {'int': 8247} |
| `processes` | {'int': 8247} |
| `pssFallbackProcesses` | {'int': 8247} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
