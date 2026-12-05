# sandbox_telemetry_parse — 2026-12-05 16:10:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1388444 lines=3080
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3068 |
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
| `chromeBrowserPssKb` | {'int': 3068} |
| `chromeGpuPssKb` | {'int': 3068} |
| `chromeOtherPssKb` | {'int': 3068} |
| `chromeProcesses` | {'int': 3068} |
| `chromeProfiles` | {'int': 3068} |
| `chromeRendererMaxPssKb` | {'int': 3068} |
| `chromeRendererPssKb` | {'int': 3068} |
| `chromeRenderers` | {'int': 3068} |
| `chromeTabs` | {'int': 3068} |
| `chromeTabsProbedProfiles` | {'int': 3068} |
| `chromeUtilityPssKb` | {'int': 3068} |
| `desktopPssKb` | {'int': 3068} |
| `hostPssKb` | {'int': 3068} |
| `kind` | {'str': 3068} |
| `memAvailableKb` | {'int': 3068} |
| `memTotalKb` | {'int': 3068} |
| `otherPssKb` | {'int': 3068} |
| `processes` | {'int': 3068} |
| `pssFallbackProcesses` | {'int': 3068} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
