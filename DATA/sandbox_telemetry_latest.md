# sandbox_telemetry_parse — 2026-12-07 09:23:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2183889 lines=4838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4826 |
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
| `chromeBrowserPssKb` | {'int': 4826} |
| `chromeGpuPssKb` | {'int': 4826} |
| `chromeOtherPssKb` | {'int': 4826} |
| `chromeProcesses` | {'int': 4826} |
| `chromeProfiles` | {'int': 4826} |
| `chromeRendererMaxPssKb` | {'int': 4826} |
| `chromeRendererPssKb` | {'int': 4826} |
| `chromeRenderers` | {'int': 4826} |
| `chromeTabs` | {'int': 4826} |
| `chromeTabsProbedProfiles` | {'int': 4826} |
| `chromeUtilityPssKb` | {'int': 4826} |
| `desktopPssKb` | {'int': 4826} |
| `hostPssKb` | {'int': 4826} |
| `kind` | {'str': 4826} |
| `memAvailableKb` | {'int': 4826} |
| `memTotalKb` | {'int': 4826} |
| `otherPssKb` | {'int': 4826} |
| `processes` | {'int': 4826} |
| `pssFallbackProcesses` | {'int': 4826} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
