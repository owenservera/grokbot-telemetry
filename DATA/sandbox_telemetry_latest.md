# sandbox_telemetry_parse — 2026-12-10 11:05:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3678092 lines=8143
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8127 |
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
| `chromeBrowserPssKb` | {'int': 8127} |
| `chromeGpuPssKb` | {'int': 8127} |
| `chromeOtherPssKb` | {'int': 8127} |
| `chromeProcesses` | {'int': 8127} |
| `chromeProfiles` | {'int': 8127} |
| `chromeRendererMaxPssKb` | {'int': 8127} |
| `chromeRendererPssKb` | {'int': 8127} |
| `chromeRenderers` | {'int': 8127} |
| `chromeTabs` | {'int': 8127} |
| `chromeTabsProbedProfiles` | {'int': 8127} |
| `chromeUtilityPssKb` | {'int': 8127} |
| `desktopPssKb` | {'int': 8127} |
| `hostPssKb` | {'int': 8127} |
| `kind` | {'str': 8127} |
| `memAvailableKb` | {'int': 8127} |
| `memTotalKb` | {'int': 8127} |
| `otherPssKb` | {'int': 8127} |
| `processes` | {'int': 8127} |
| `pssFallbackProcesses` | {'int': 8127} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
