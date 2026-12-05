# sandbox_telemetry_parse — 2026-12-05 09:25:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1269513 lines=2817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2805 |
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
| `chromeBrowserPssKb` | {'int': 2805} |
| `chromeGpuPssKb` | {'int': 2805} |
| `chromeOtherPssKb` | {'int': 2805} |
| `chromeProcesses` | {'int': 2805} |
| `chromeProfiles` | {'int': 2805} |
| `chromeRendererMaxPssKb` | {'int': 2805} |
| `chromeRendererPssKb` | {'int': 2805} |
| `chromeRenderers` | {'int': 2805} |
| `chromeTabs` | {'int': 2805} |
| `chromeTabsProbedProfiles` | {'int': 2805} |
| `chromeUtilityPssKb` | {'int': 2805} |
| `desktopPssKb` | {'int': 2805} |
| `hostPssKb` | {'int': 2805} |
| `kind` | {'str': 2805} |
| `memAvailableKb` | {'int': 2805} |
| `memTotalKb` | {'int': 2805} |
| `otherPssKb` | {'int': 2805} |
| `processes` | {'int': 2805} |
| `pssFallbackProcesses` | {'int': 2805} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
