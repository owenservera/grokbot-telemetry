# sandbox_telemetry_parse — 2026-12-08 08:01:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2661132 lines=5892
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5880 |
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
| `chromeBrowserPssKb` | {'int': 5880} |
| `chromeGpuPssKb` | {'int': 5880} |
| `chromeOtherPssKb` | {'int': 5880} |
| `chromeProcesses` | {'int': 5880} |
| `chromeProfiles` | {'int': 5880} |
| `chromeRendererMaxPssKb` | {'int': 5880} |
| `chromeRendererPssKb` | {'int': 5880} |
| `chromeRenderers` | {'int': 5880} |
| `chromeTabs` | {'int': 5880} |
| `chromeTabsProbedProfiles` | {'int': 5880} |
| `chromeUtilityPssKb` | {'int': 5880} |
| `desktopPssKb` | {'int': 5880} |
| `hostPssKb` | {'int': 5880} |
| `kind` | {'str': 5880} |
| `memAvailableKb` | {'int': 5880} |
| `memTotalKb` | {'int': 5880} |
| `otherPssKb` | {'int': 5880} |
| `processes` | {'int': 5880} |
| `pssFallbackProcesses` | {'int': 5880} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
