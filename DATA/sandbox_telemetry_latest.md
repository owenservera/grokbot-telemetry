# sandbox_telemetry_parse — 2026-12-06 12:54:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1776962 lines=3939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3927 |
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
| `chromeBrowserPssKb` | {'int': 3927} |
| `chromeGpuPssKb` | {'int': 3927} |
| `chromeOtherPssKb` | {'int': 3927} |
| `chromeProcesses` | {'int': 3927} |
| `chromeProfiles` | {'int': 3927} |
| `chromeRendererMaxPssKb` | {'int': 3927} |
| `chromeRendererPssKb` | {'int': 3927} |
| `chromeRenderers` | {'int': 3927} |
| `chromeTabs` | {'int': 3927} |
| `chromeTabsProbedProfiles` | {'int': 3927} |
| `chromeUtilityPssKb` | {'int': 3927} |
| `desktopPssKb` | {'int': 3927} |
| `hostPssKb` | {'int': 3927} |
| `kind` | {'str': 3927} |
| `memAvailableKb` | {'int': 3927} |
| `memTotalKb` | {'int': 3927} |
| `otherPssKb` | {'int': 3927} |
| `processes` | {'int': 3927} |
| `pssFallbackProcesses` | {'int': 3927} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
