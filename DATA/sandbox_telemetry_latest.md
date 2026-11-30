# sandbox_telemetry_parse — 2026-11-30 01:12:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1642714 lines=3637
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3629 |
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
| `chromeBrowserPssKb` | {'int': 3629} |
| `chromeGpuPssKb` | {'int': 3629} |
| `chromeOtherPssKb` | {'int': 3629} |
| `chromeProcesses` | {'int': 3629} |
| `chromeProfiles` | {'int': 3629} |
| `chromeRendererMaxPssKb` | {'int': 3629} |
| `chromeRendererPssKb` | {'int': 3629} |
| `chromeRenderers` | {'int': 3629} |
| `chromeTabs` | {'int': 3629} |
| `chromeTabsProbedProfiles` | {'int': 3629} |
| `chromeUtilityPssKb` | {'int': 3629} |
| `desktopPssKb` | {'int': 3629} |
| `hostPssKb` | {'int': 3629} |
| `kind` | {'str': 3629} |
| `memAvailableKb` | {'int': 3629} |
| `memTotalKb` | {'int': 3629} |
| `otherPssKb` | {'int': 3629} |
| `processes` | {'int': 3629} |
| `pssFallbackProcesses` | {'int': 3629} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
