# sandbox_telemetry_parse — 2026-12-10 06:26:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3583435 lines=7934
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7918 |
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
| `chromeBrowserPssKb` | {'int': 7918} |
| `chromeGpuPssKb` | {'int': 7918} |
| `chromeOtherPssKb` | {'int': 7918} |
| `chromeProcesses` | {'int': 7918} |
| `chromeProfiles` | {'int': 7918} |
| `chromeRendererMaxPssKb` | {'int': 7918} |
| `chromeRendererPssKb` | {'int': 7918} |
| `chromeRenderers` | {'int': 7918} |
| `chromeTabs` | {'int': 7918} |
| `chromeTabsProbedProfiles` | {'int': 7918} |
| `chromeUtilityPssKb` | {'int': 7918} |
| `desktopPssKb` | {'int': 7918} |
| `hostPssKb` | {'int': 7918} |
| `kind` | {'str': 7918} |
| `memAvailableKb` | {'int': 7918} |
| `memTotalKb` | {'int': 7918} |
| `otherPssKb` | {'int': 7918} |
| `processes` | {'int': 7918} |
| `pssFallbackProcesses` | {'int': 7918} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
