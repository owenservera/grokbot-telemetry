# sandbox_telemetry_parse — 2026-12-01 07:56:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2225768 lines=4926
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4918 |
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
| `chromeBrowserPssKb` | {'int': 4918} |
| `chromeGpuPssKb` | {'int': 4918} |
| `chromeOtherPssKb` | {'int': 4918} |
| `chromeProcesses` | {'int': 4918} |
| `chromeProfiles` | {'int': 4918} |
| `chromeRendererMaxPssKb` | {'int': 4918} |
| `chromeRendererPssKb` | {'int': 4918} |
| `chromeRenderers` | {'int': 4918} |
| `chromeTabs` | {'int': 4918} |
| `chromeTabsProbedProfiles` | {'int': 4918} |
| `chromeUtilityPssKb` | {'int': 4918} |
| `desktopPssKb` | {'int': 4918} |
| `hostPssKb` | {'int': 4918} |
| `kind` | {'str': 4918} |
| `memAvailableKb` | {'int': 4918} |
| `memTotalKb` | {'int': 4918} |
| `otherPssKb` | {'int': 4918} |
| `processes` | {'int': 4918} |
| `pssFallbackProcesses` | {'int': 4918} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
