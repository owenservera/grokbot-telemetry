# sandbox_telemetry_parse — 2026-11-29 05:21:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1231799 lines=2729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2721 |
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
| `chromeBrowserPssKb` | {'int': 2721} |
| `chromeGpuPssKb` | {'int': 2721} |
| `chromeOtherPssKb` | {'int': 2721} |
| `chromeProcesses` | {'int': 2721} |
| `chromeProfiles` | {'int': 2721} |
| `chromeRendererMaxPssKb` | {'int': 2721} |
| `chromeRendererPssKb` | {'int': 2721} |
| `chromeRenderers` | {'int': 2721} |
| `chromeTabs` | {'int': 2721} |
| `chromeTabsProbedProfiles` | {'int': 2721} |
| `chromeUtilityPssKb` | {'int': 2721} |
| `desktopPssKb` | {'int': 2721} |
| `hostPssKb` | {'int': 2721} |
| `kind` | {'str': 2721} |
| `memAvailableKb` | {'int': 2721} |
| `memTotalKb` | {'int': 2721} |
| `otherPssKb` | {'int': 2721} |
| `processes` | {'int': 2721} |
| `pssFallbackProcesses` | {'int': 2721} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
