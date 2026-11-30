# sandbox_telemetry_parse — 2026-11-30 10:04:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1808710 lines=4004
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3996 |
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
| `chromeBrowserPssKb` | {'int': 3996} |
| `chromeGpuPssKb` | {'int': 3996} |
| `chromeOtherPssKb` | {'int': 3996} |
| `chromeProcesses` | {'int': 3996} |
| `chromeProfiles` | {'int': 3996} |
| `chromeRendererMaxPssKb` | {'int': 3996} |
| `chromeRendererPssKb` | {'int': 3996} |
| `chromeRenderers` | {'int': 3996} |
| `chromeTabs` | {'int': 3996} |
| `chromeTabsProbedProfiles` | {'int': 3996} |
| `chromeUtilityPssKb` | {'int': 3996} |
| `desktopPssKb` | {'int': 3996} |
| `hostPssKb` | {'int': 3996} |
| `kind` | {'str': 3996} |
| `memAvailableKb` | {'int': 3996} |
| `memTotalKb` | {'int': 3996} |
| `otherPssKb` | {'int': 3996} |
| `processes` | {'int': 3996} |
| `pssFallbackProcesses` | {'int': 3996} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
