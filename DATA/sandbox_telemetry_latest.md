# sandbox_telemetry_parse — 2026-12-10 05:58:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3573936 lines=7913
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7897 |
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
| `chromeBrowserPssKb` | {'int': 7897} |
| `chromeGpuPssKb` | {'int': 7897} |
| `chromeOtherPssKb` | {'int': 7897} |
| `chromeProcesses` | {'int': 7897} |
| `chromeProfiles` | {'int': 7897} |
| `chromeRendererMaxPssKb` | {'int': 7897} |
| `chromeRendererPssKb` | {'int': 7897} |
| `chromeRenderers` | {'int': 7897} |
| `chromeTabs` | {'int': 7897} |
| `chromeTabsProbedProfiles` | {'int': 7897} |
| `chromeUtilityPssKb` | {'int': 7897} |
| `desktopPssKb` | {'int': 7897} |
| `hostPssKb` | {'int': 7897} |
| `kind` | {'str': 7897} |
| `memAvailableKb` | {'int': 7897} |
| `memTotalKb` | {'int': 7897} |
| `otherPssKb` | {'int': 7897} |
| `processes` | {'int': 7897} |
| `pssFallbackProcesses` | {'int': 7897} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
