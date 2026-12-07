# sandbox_telemetry_parse — 2026-12-07 14:38:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2301656 lines=5098
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5086 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5086} |
| `chromeGpuPssKb` | {'int': 5086} |
| `chromeOtherPssKb` | {'int': 5086} |
| `chromeProcesses` | {'int': 5086} |
| `chromeProfiles` | {'int': 5086} |
| `chromeRendererMaxPssKb` | {'int': 5086} |
| `chromeRendererPssKb` | {'int': 5086} |
| `chromeRenderers` | {'int': 5086} |
| `chromeTabs` | {'int': 5086} |
| `chromeTabsProbedProfiles` | {'int': 5086} |
| `chromeUtilityPssKb` | {'int': 5086} |
| `desktopPssKb` | {'int': 5086} |
| `hostPssKb` | {'int': 5086} |
| `kind` | {'str': 5086} |
| `memAvailableKb` | {'int': 5086} |
| `memTotalKb` | {'int': 5086} |
| `otherPssKb` | {'int': 5086} |
| `processes` | {'int': 5086} |
| `pssFallbackProcesses` | {'int': 5086} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
