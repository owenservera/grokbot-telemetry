# sandbox_telemetry_parse — 2026-11-30 05:07:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1714170 lines=3795
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3787 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3787} |
| `chromeGpuPssKb` | {'int': 3787} |
| `chromeOtherPssKb` | {'int': 3787} |
| `chromeProcesses` | {'int': 3787} |
| `chromeProfiles` | {'int': 3787} |
| `chromeRendererMaxPssKb` | {'int': 3787} |
| `chromeRendererPssKb` | {'int': 3787} |
| `chromeRenderers` | {'int': 3787} |
| `chromeTabs` | {'int': 3787} |
| `chromeTabsProbedProfiles` | {'int': 3787} |
| `chromeUtilityPssKb` | {'int': 3787} |
| `desktopPssKb` | {'int': 3787} |
| `hostPssKb` | {'int': 3787} |
| `kind` | {'str': 3787} |
| `memAvailableKb` | {'int': 3787} |
| `memTotalKb` | {'int': 3787} |
| `otherPssKb` | {'int': 3787} |
| `processes` | {'int': 3787} |
| `pssFallbackProcesses` | {'int': 3787} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
