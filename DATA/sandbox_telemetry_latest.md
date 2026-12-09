# sandbox_telemetry_parse — 2026-12-10 00:15:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3451375 lines=7642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7626 |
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
| `chromeBrowserPssKb` | {'int': 7626} |
| `chromeGpuPssKb` | {'int': 7626} |
| `chromeOtherPssKb` | {'int': 7626} |
| `chromeProcesses` | {'int': 7626} |
| `chromeProfiles` | {'int': 7626} |
| `chromeRendererMaxPssKb` | {'int': 7626} |
| `chromeRendererPssKb` | {'int': 7626} |
| `chromeRenderers` | {'int': 7626} |
| `chromeTabs` | {'int': 7626} |
| `chromeTabsProbedProfiles` | {'int': 7626} |
| `chromeUtilityPssKb` | {'int': 7626} |
| `desktopPssKb` | {'int': 7626} |
| `hostPssKb` | {'int': 7626} |
| `kind` | {'str': 7626} |
| `memAvailableKb` | {'int': 7626} |
| `memTotalKb` | {'int': 7626} |
| `otherPssKb` | {'int': 7626} |
| `processes` | {'int': 7626} |
| `pssFallbackProcesses` | {'int': 7626} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
