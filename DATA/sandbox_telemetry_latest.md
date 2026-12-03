# sandbox_telemetry_parse — 2026-12-04 00:32:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=654840 lines=1456
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1446 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1446} |
| `chromeGpuPssKb` | {'int': 1446} |
| `chromeOtherPssKb` | {'int': 1446} |
| `chromeProcesses` | {'int': 1446} |
| `chromeProfiles` | {'int': 1446} |
| `chromeRendererMaxPssKb` | {'int': 1446} |
| `chromeRendererPssKb` | {'int': 1446} |
| `chromeRenderers` | {'int': 1446} |
| `chromeTabs` | {'int': 1446} |
| `chromeTabsProbedProfiles` | {'int': 1446} |
| `chromeUtilityPssKb` | {'int': 1446} |
| `desktopPssKb` | {'int': 1446} |
| `hostPssKb` | {'int': 1446} |
| `kind` | {'str': 1446} |
| `memAvailableKb` | {'int': 1446} |
| `memTotalKb` | {'int': 1446} |
| `otherPssKb` | {'int': 1446} |
| `processes` | {'int': 1446} |
| `pssFallbackProcesses` | {'int': 1446} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
