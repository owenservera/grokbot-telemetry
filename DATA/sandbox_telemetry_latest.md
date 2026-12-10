# sandbox_telemetry_parse — 2026-12-10 06:10:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3578456 lines=7923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7907 |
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
| `chromeBrowserPssKb` | {'int': 7907} |
| `chromeGpuPssKb` | {'int': 7907} |
| `chromeOtherPssKb` | {'int': 7907} |
| `chromeProcesses` | {'int': 7907} |
| `chromeProfiles` | {'int': 7907} |
| `chromeRendererMaxPssKb` | {'int': 7907} |
| `chromeRendererPssKb` | {'int': 7907} |
| `chromeRenderers` | {'int': 7907} |
| `chromeTabs` | {'int': 7907} |
| `chromeTabsProbedProfiles` | {'int': 7907} |
| `chromeUtilityPssKb` | {'int': 7907} |
| `desktopPssKb` | {'int': 7907} |
| `hostPssKb` | {'int': 7907} |
| `kind` | {'str': 7907} |
| `memAvailableKb` | {'int': 7907} |
| `memTotalKb` | {'int': 7907} |
| `otherPssKb` | {'int': 7907} |
| `processes` | {'int': 7907} |
| `pssFallbackProcesses` | {'int': 7907} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
