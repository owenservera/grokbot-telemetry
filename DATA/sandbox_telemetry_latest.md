# sandbox_telemetry_parse — 2026-11-29 16:40:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1472516 lines=3261
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3253 |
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
| `chromeBrowserPssKb` | {'int': 3253} |
| `chromeGpuPssKb` | {'int': 3253} |
| `chromeOtherPssKb` | {'int': 3253} |
| `chromeProcesses` | {'int': 3253} |
| `chromeProfiles` | {'int': 3253} |
| `chromeRendererMaxPssKb` | {'int': 3253} |
| `chromeRendererPssKb` | {'int': 3253} |
| `chromeRenderers` | {'int': 3253} |
| `chromeTabs` | {'int': 3253} |
| `chromeTabsProbedProfiles` | {'int': 3253} |
| `chromeUtilityPssKb` | {'int': 3253} |
| `desktopPssKb` | {'int': 3253} |
| `hostPssKb` | {'int': 3253} |
| `kind` | {'str': 3253} |
| `memAvailableKb` | {'int': 3253} |
| `memTotalKb` | {'int': 3253} |
| `otherPssKb` | {'int': 3253} |
| `processes` | {'int': 3253} |
| `pssFallbackProcesses` | {'int': 3253} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
