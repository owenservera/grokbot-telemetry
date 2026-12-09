# sandbox_telemetry_parse — 2026-12-09 21:24:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3396645 lines=7521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7505 |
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
| `chromeBrowserPssKb` | {'int': 7505} |
| `chromeGpuPssKb` | {'int': 7505} |
| `chromeOtherPssKb` | {'int': 7505} |
| `chromeProcesses` | {'int': 7505} |
| `chromeProfiles` | {'int': 7505} |
| `chromeRendererMaxPssKb` | {'int': 7505} |
| `chromeRendererPssKb` | {'int': 7505} |
| `chromeRenderers` | {'int': 7505} |
| `chromeTabs` | {'int': 7505} |
| `chromeTabsProbedProfiles` | {'int': 7505} |
| `chromeUtilityPssKb` | {'int': 7505} |
| `desktopPssKb` | {'int': 7505} |
| `hostPssKb` | {'int': 7505} |
| `kind` | {'str': 7505} |
| `memAvailableKb` | {'int': 7505} |
| `memTotalKb` | {'int': 7505} |
| `otherPssKb` | {'int': 7505} |
| `processes` | {'int': 7505} |
| `pssFallbackProcesses` | {'int': 7505} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
