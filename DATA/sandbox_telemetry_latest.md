# sandbox_telemetry_parse — 2026-12-10 08:43:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3631444 lines=8040
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8024 |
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
| `chromeBrowserPssKb` | {'int': 8024} |
| `chromeGpuPssKb` | {'int': 8024} |
| `chromeOtherPssKb` | {'int': 8024} |
| `chromeProcesses` | {'int': 8024} |
| `chromeProfiles` | {'int': 8024} |
| `chromeRendererMaxPssKb` | {'int': 8024} |
| `chromeRendererPssKb` | {'int': 8024} |
| `chromeRenderers` | {'int': 8024} |
| `chromeTabs` | {'int': 8024} |
| `chromeTabsProbedProfiles` | {'int': 8024} |
| `chromeUtilityPssKb` | {'int': 8024} |
| `desktopPssKb` | {'int': 8024} |
| `hostPssKb` | {'int': 8024} |
| `kind` | {'str': 8024} |
| `memAvailableKb` | {'int': 8024} |
| `memTotalKb` | {'int': 8024} |
| `otherPssKb` | {'int': 8024} |
| `processes` | {'int': 8024} |
| `pssFallbackProcesses` | {'int': 8024} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
