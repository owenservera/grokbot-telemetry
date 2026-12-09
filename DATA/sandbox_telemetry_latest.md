# sandbox_telemetry_parse — 2026-12-09 20:53:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3386226 lines=7498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7482 |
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
| `chromeBrowserPssKb` | {'int': 7482} |
| `chromeGpuPssKb` | {'int': 7482} |
| `chromeOtherPssKb` | {'int': 7482} |
| `chromeProcesses` | {'int': 7482} |
| `chromeProfiles` | {'int': 7482} |
| `chromeRendererMaxPssKb` | {'int': 7482} |
| `chromeRendererPssKb` | {'int': 7482} |
| `chromeRenderers` | {'int': 7482} |
| `chromeTabs` | {'int': 7482} |
| `chromeTabsProbedProfiles` | {'int': 7482} |
| `chromeUtilityPssKb` | {'int': 7482} |
| `desktopPssKb` | {'int': 7482} |
| `hostPssKb` | {'int': 7482} |
| `kind` | {'str': 7482} |
| `memAvailableKb` | {'int': 7482} |
| `memTotalKb` | {'int': 7482} |
| `otherPssKb` | {'int': 7482} |
| `processes` | {'int': 7482} |
| `pssFallbackProcesses` | {'int': 7482} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
