# sandbox_telemetry_parse — 2026-11-29 08:31:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1301927 lines=2884
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2876 |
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
| `chromeBrowserPssKb` | {'int': 2876} |
| `chromeGpuPssKb` | {'int': 2876} |
| `chromeOtherPssKb` | {'int': 2876} |
| `chromeProcesses` | {'int': 2876} |
| `chromeProfiles` | {'int': 2876} |
| `chromeRendererMaxPssKb` | {'int': 2876} |
| `chromeRendererPssKb` | {'int': 2876} |
| `chromeRenderers` | {'int': 2876} |
| `chromeTabs` | {'int': 2876} |
| `chromeTabsProbedProfiles` | {'int': 2876} |
| `chromeUtilityPssKb` | {'int': 2876} |
| `desktopPssKb` | {'int': 2876} |
| `hostPssKb` | {'int': 2876} |
| `kind` | {'str': 2876} |
| `memAvailableKb` | {'int': 2876} |
| `memTotalKb` | {'int': 2876} |
| `otherPssKb` | {'int': 2876} |
| `processes` | {'int': 2876} |
| `pssFallbackProcesses` | {'int': 2876} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
