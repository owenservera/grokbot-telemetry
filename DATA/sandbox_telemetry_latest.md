# sandbox_telemetry_parse — 2026-12-06 10:17:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1722659 lines=3819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3807 |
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
| `chromeBrowserPssKb` | {'int': 3807} |
| `chromeGpuPssKb` | {'int': 3807} |
| `chromeOtherPssKb` | {'int': 3807} |
| `chromeProcesses` | {'int': 3807} |
| `chromeProfiles` | {'int': 3807} |
| `chromeRendererMaxPssKb` | {'int': 3807} |
| `chromeRendererPssKb` | {'int': 3807} |
| `chromeRenderers` | {'int': 3807} |
| `chromeTabs` | {'int': 3807} |
| `chromeTabsProbedProfiles` | {'int': 3807} |
| `chromeUtilityPssKb` | {'int': 3807} |
| `desktopPssKb` | {'int': 3807} |
| `hostPssKb` | {'int': 3807} |
| `kind` | {'str': 3807} |
| `memAvailableKb` | {'int': 3807} |
| `memTotalKb` | {'int': 3807} |
| `otherPssKb` | {'int': 3807} |
| `processes` | {'int': 3807} |
| `pssFallbackProcesses` | {'int': 3807} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
