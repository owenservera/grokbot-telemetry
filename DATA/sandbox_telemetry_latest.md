# sandbox_telemetry_parse — 2026-12-10 06:12:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3578908 lines=7924
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7908 |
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
| `chromeBrowserPssKb` | {'int': 7908} |
| `chromeGpuPssKb` | {'int': 7908} |
| `chromeOtherPssKb` | {'int': 7908} |
| `chromeProcesses` | {'int': 7908} |
| `chromeProfiles` | {'int': 7908} |
| `chromeRendererMaxPssKb` | {'int': 7908} |
| `chromeRendererPssKb` | {'int': 7908} |
| `chromeRenderers` | {'int': 7908} |
| `chromeTabs` | {'int': 7908} |
| `chromeTabsProbedProfiles` | {'int': 7908} |
| `chromeUtilityPssKb` | {'int': 7908} |
| `desktopPssKb` | {'int': 7908} |
| `hostPssKb` | {'int': 7908} |
| `kind` | {'str': 7908} |
| `memAvailableKb` | {'int': 7908} |
| `memTotalKb` | {'int': 7908} |
| `otherPssKb` | {'int': 7908} |
| `processes` | {'int': 7908} |
| `pssFallbackProcesses` | {'int': 7908} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
