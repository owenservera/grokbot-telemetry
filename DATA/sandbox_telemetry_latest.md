# sandbox_telemetry_parse — 2026-12-06 09:25:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1705460 lines=3781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3769 |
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
| `chromeBrowserPssKb` | {'int': 3769} |
| `chromeGpuPssKb` | {'int': 3769} |
| `chromeOtherPssKb` | {'int': 3769} |
| `chromeProcesses` | {'int': 3769} |
| `chromeProfiles` | {'int': 3769} |
| `chromeRendererMaxPssKb` | {'int': 3769} |
| `chromeRendererPssKb` | {'int': 3769} |
| `chromeRenderers` | {'int': 3769} |
| `chromeTabs` | {'int': 3769} |
| `chromeTabsProbedProfiles` | {'int': 3769} |
| `chromeUtilityPssKb` | {'int': 3769} |
| `desktopPssKb` | {'int': 3769} |
| `hostPssKb` | {'int': 3769} |
| `kind` | {'str': 3769} |
| `memAvailableKb` | {'int': 3769} |
| `memTotalKb` | {'int': 3769} |
| `otherPssKb` | {'int': 3769} |
| `processes` | {'int': 3769} |
| `pssFallbackProcesses` | {'int': 3769} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
