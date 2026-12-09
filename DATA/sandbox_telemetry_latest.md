# sandbox_telemetry_parse — 2026-12-09 05:16:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3079733 lines=6819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6805 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6805} |
| `chromeGpuPssKb` | {'int': 6805} |
| `chromeOtherPssKb` | {'int': 6805} |
| `chromeProcesses` | {'int': 6805} |
| `chromeProfiles` | {'int': 6805} |
| `chromeRendererMaxPssKb` | {'int': 6805} |
| `chromeRendererPssKb` | {'int': 6805} |
| `chromeRenderers` | {'int': 6805} |
| `chromeTabs` | {'int': 6805} |
| `chromeTabsProbedProfiles` | {'int': 6805} |
| `chromeUtilityPssKb` | {'int': 6805} |
| `desktopPssKb` | {'int': 6805} |
| `hostPssKb` | {'int': 6805} |
| `kind` | {'str': 6805} |
| `memAvailableKb` | {'int': 6805} |
| `memTotalKb` | {'int': 6805} |
| `otherPssKb` | {'int': 6805} |
| `processes` | {'int': 6805} |
| `pssFallbackProcesses` | {'int': 6805} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
