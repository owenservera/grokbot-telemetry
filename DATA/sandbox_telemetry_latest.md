# sandbox_telemetry_parse — 2026-12-01 04:52:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2174682 lines=4813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4805 |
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
| `chromeBrowserPssKb` | {'int': 4805} |
| `chromeGpuPssKb` | {'int': 4805} |
| `chromeOtherPssKb` | {'int': 4805} |
| `chromeProcesses` | {'int': 4805} |
| `chromeProfiles` | {'int': 4805} |
| `chromeRendererMaxPssKb` | {'int': 4805} |
| `chromeRendererPssKb` | {'int': 4805} |
| `chromeRenderers` | {'int': 4805} |
| `chromeTabs` | {'int': 4805} |
| `chromeTabsProbedProfiles` | {'int': 4805} |
| `chromeUtilityPssKb` | {'int': 4805} |
| `desktopPssKb` | {'int': 4805} |
| `hostPssKb` | {'int': 4805} |
| `kind` | {'str': 4805} |
| `memAvailableKb` | {'int': 4805} |
| `memTotalKb` | {'int': 4805} |
| `otherPssKb` | {'int': 4805} |
| `processes` | {'int': 4805} |
| `pssFallbackProcesses` | {'int': 4805} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
