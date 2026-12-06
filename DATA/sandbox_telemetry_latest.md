# sandbox_telemetry_parse — 2026-12-06 10:41:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1733521 lines=3843
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3831 |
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
| `chromeBrowserPssKb` | {'int': 3831} |
| `chromeGpuPssKb` | {'int': 3831} |
| `chromeOtherPssKb` | {'int': 3831} |
| `chromeProcesses` | {'int': 3831} |
| `chromeProfiles` | {'int': 3831} |
| `chromeRendererMaxPssKb` | {'int': 3831} |
| `chromeRendererPssKb` | {'int': 3831} |
| `chromeRenderers` | {'int': 3831} |
| `chromeTabs` | {'int': 3831} |
| `chromeTabsProbedProfiles` | {'int': 3831} |
| `chromeUtilityPssKb` | {'int': 3831} |
| `desktopPssKb` | {'int': 3831} |
| `hostPssKb` | {'int': 3831} |
| `kind` | {'str': 3831} |
| `memAvailableKb` | {'int': 3831} |
| `memTotalKb` | {'int': 3831} |
| `otherPssKb` | {'int': 3831} |
| `processes` | {'int': 3831} |
| `pssFallbackProcesses` | {'int': 3831} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
