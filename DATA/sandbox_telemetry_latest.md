# sandbox_telemetry_parse — 2026-12-10 08:34:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3629180 lines=8035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8019 |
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
| `chromeBrowserPssKb` | {'int': 8019} |
| `chromeGpuPssKb` | {'int': 8019} |
| `chromeOtherPssKb` | {'int': 8019} |
| `chromeProcesses` | {'int': 8019} |
| `chromeProfiles` | {'int': 8019} |
| `chromeRendererMaxPssKb` | {'int': 8019} |
| `chromeRendererPssKb` | {'int': 8019} |
| `chromeRenderers` | {'int': 8019} |
| `chromeTabs` | {'int': 8019} |
| `chromeTabsProbedProfiles` | {'int': 8019} |
| `chromeUtilityPssKb` | {'int': 8019} |
| `desktopPssKb` | {'int': 8019} |
| `hostPssKb` | {'int': 8019} |
| `kind` | {'str': 8019} |
| `memAvailableKb` | {'int': 8019} |
| `memTotalKb` | {'int': 8019} |
| `otherPssKb` | {'int': 8019} |
| `processes` | {'int': 8019} |
| `pssFallbackProcesses` | {'int': 8019} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
