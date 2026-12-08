# sandbox_telemetry_parse — 2026-12-08 12:02:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2746188 lines=6080
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6068 |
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
| `chromeBrowserPssKb` | {'int': 6068} |
| `chromeGpuPssKb` | {'int': 6068} |
| `chromeOtherPssKb` | {'int': 6068} |
| `chromeProcesses` | {'int': 6068} |
| `chromeProfiles` | {'int': 6068} |
| `chromeRendererMaxPssKb` | {'int': 6068} |
| `chromeRendererPssKb` | {'int': 6068} |
| `chromeRenderers` | {'int': 6068} |
| `chromeTabs` | {'int': 6068} |
| `chromeTabsProbedProfiles` | {'int': 6068} |
| `chromeUtilityPssKb` | {'int': 6068} |
| `desktopPssKb` | {'int': 6068} |
| `hostPssKb` | {'int': 6068} |
| `kind` | {'str': 6068} |
| `memAvailableKb` | {'int': 6068} |
| `memTotalKb` | {'int': 6068} |
| `otherPssKb` | {'int': 6068} |
| `processes` | {'int': 6068} |
| `pssFallbackProcesses` | {'int': 6068} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
