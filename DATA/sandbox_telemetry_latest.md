# sandbox_telemetry_parse — 2026-12-09 22:36:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3419258 lines=7571
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7555 |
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
| `chromeBrowserPssKb` | {'int': 7555} |
| `chromeGpuPssKb` | {'int': 7555} |
| `chromeOtherPssKb` | {'int': 7555} |
| `chromeProcesses` | {'int': 7555} |
| `chromeProfiles` | {'int': 7555} |
| `chromeRendererMaxPssKb` | {'int': 7555} |
| `chromeRendererPssKb` | {'int': 7555} |
| `chromeRenderers` | {'int': 7555} |
| `chromeTabs` | {'int': 7555} |
| `chromeTabsProbedProfiles` | {'int': 7555} |
| `chromeUtilityPssKb` | {'int': 7555} |
| `desktopPssKb` | {'int': 7555} |
| `hostPssKb` | {'int': 7555} |
| `kind` | {'str': 7555} |
| `memAvailableKb` | {'int': 7555} |
| `memTotalKb` | {'int': 7555} |
| `otherPssKb` | {'int': 7555} |
| `processes` | {'int': 7555} |
| `pssFallbackProcesses` | {'int': 7555} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
