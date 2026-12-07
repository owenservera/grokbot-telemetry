# sandbox_telemetry_parse — 2026-12-07 14:16:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2294861 lines=5083
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5071 |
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
| `chromeBrowserPssKb` | {'int': 5071} |
| `chromeGpuPssKb` | {'int': 5071} |
| `chromeOtherPssKb` | {'int': 5071} |
| `chromeProcesses` | {'int': 5071} |
| `chromeProfiles` | {'int': 5071} |
| `chromeRendererMaxPssKb` | {'int': 5071} |
| `chromeRendererPssKb` | {'int': 5071} |
| `chromeRenderers` | {'int': 5071} |
| `chromeTabs` | {'int': 5071} |
| `chromeTabsProbedProfiles` | {'int': 5071} |
| `chromeUtilityPssKb` | {'int': 5071} |
| `desktopPssKb` | {'int': 5071} |
| `hostPssKb` | {'int': 5071} |
| `kind` | {'str': 5071} |
| `memAvailableKb` | {'int': 5071} |
| `memTotalKb` | {'int': 5071} |
| `otherPssKb` | {'int': 5071} |
| `processes` | {'int': 5071} |
| `pssFallbackProcesses` | {'int': 5071} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
