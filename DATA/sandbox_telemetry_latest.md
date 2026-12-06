# sandbox_telemetry_parse — 2026-12-06 16:13:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1836214 lines=4070
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4058 |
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
| `chromeBrowserPssKb` | {'int': 4058} |
| `chromeGpuPssKb` | {'int': 4058} |
| `chromeOtherPssKb` | {'int': 4058} |
| `chromeProcesses` | {'int': 4058} |
| `chromeProfiles` | {'int': 4058} |
| `chromeRendererMaxPssKb` | {'int': 4058} |
| `chromeRendererPssKb` | {'int': 4058} |
| `chromeRenderers` | {'int': 4058} |
| `chromeTabs` | {'int': 4058} |
| `chromeTabsProbedProfiles` | {'int': 4058} |
| `chromeUtilityPssKb` | {'int': 4058} |
| `desktopPssKb` | {'int': 4058} |
| `hostPssKb` | {'int': 4058} |
| `kind` | {'str': 4058} |
| `memAvailableKb` | {'int': 4058} |
| `memTotalKb` | {'int': 4058} |
| `otherPssKb` | {'int': 4058} |
| `processes` | {'int': 4058} |
| `pssFallbackProcesses` | {'int': 4058} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
