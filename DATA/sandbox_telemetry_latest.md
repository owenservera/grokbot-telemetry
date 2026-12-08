# sandbox_telemetry_parse — 2026-12-08 14:47:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2796379 lines=6191
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6179 |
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
| `chromeBrowserPssKb` | {'int': 6179} |
| `chromeGpuPssKb` | {'int': 6179} |
| `chromeOtherPssKb` | {'int': 6179} |
| `chromeProcesses` | {'int': 6179} |
| `chromeProfiles` | {'int': 6179} |
| `chromeRendererMaxPssKb` | {'int': 6179} |
| `chromeRendererPssKb` | {'int': 6179} |
| `chromeRenderers` | {'int': 6179} |
| `chromeTabs` | {'int': 6179} |
| `chromeTabsProbedProfiles` | {'int': 6179} |
| `chromeUtilityPssKb` | {'int': 6179} |
| `desktopPssKb` | {'int': 6179} |
| `hostPssKb` | {'int': 6179} |
| `kind` | {'str': 6179} |
| `memAvailableKb` | {'int': 6179} |
| `memTotalKb` | {'int': 6179} |
| `otherPssKb` | {'int': 6179} |
| `processes` | {'int': 6179} |
| `pssFallbackProcesses` | {'int': 6179} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
