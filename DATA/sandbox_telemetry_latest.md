# sandbox_telemetry_parse — 2026-12-05 16:50:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1399759 lines=3105
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3093 |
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
| `chromeBrowserPssKb` | {'int': 3093} |
| `chromeGpuPssKb` | {'int': 3093} |
| `chromeOtherPssKb` | {'int': 3093} |
| `chromeProcesses` | {'int': 3093} |
| `chromeProfiles` | {'int': 3093} |
| `chromeRendererMaxPssKb` | {'int': 3093} |
| `chromeRendererPssKb` | {'int': 3093} |
| `chromeRenderers` | {'int': 3093} |
| `chromeTabs` | {'int': 3093} |
| `chromeTabsProbedProfiles` | {'int': 3093} |
| `chromeUtilityPssKb` | {'int': 3093} |
| `desktopPssKb` | {'int': 3093} |
| `hostPssKb` | {'int': 3093} |
| `kind` | {'str': 3093} |
| `memAvailableKb` | {'int': 3093} |
| `memTotalKb` | {'int': 3093} |
| `otherPssKb` | {'int': 3093} |
| `processes` | {'int': 3093} |
| `pssFallbackProcesses` | {'int': 3093} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
