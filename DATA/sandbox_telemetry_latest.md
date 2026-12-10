# sandbox_telemetry_parse — 2026-12-10 05:25:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3562631 lines=7888
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7872 |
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
| `chromeBrowserPssKb` | {'int': 7872} |
| `chromeGpuPssKb` | {'int': 7872} |
| `chromeOtherPssKb` | {'int': 7872} |
| `chromeProcesses` | {'int': 7872} |
| `chromeProfiles` | {'int': 7872} |
| `chromeRendererMaxPssKb` | {'int': 7872} |
| `chromeRendererPssKb` | {'int': 7872} |
| `chromeRenderers` | {'int': 7872} |
| `chromeTabs` | {'int': 7872} |
| `chromeTabsProbedProfiles` | {'int': 7872} |
| `chromeUtilityPssKb` | {'int': 7872} |
| `desktopPssKb` | {'int': 7872} |
| `hostPssKb` | {'int': 7872} |
| `kind` | {'str': 7872} |
| `memAvailableKb` | {'int': 7872} |
| `memTotalKb` | {'int': 7872} |
| `otherPssKb` | {'int': 7872} |
| `processes` | {'int': 7872} |
| `pssFallbackProcesses` | {'int': 7872} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
