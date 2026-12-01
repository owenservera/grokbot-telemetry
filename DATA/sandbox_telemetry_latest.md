# sandbox_telemetry_parse — 2026-12-01 04:19:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2165637 lines=4793
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4785 |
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
| `chromeBrowserPssKb` | {'int': 4785} |
| `chromeGpuPssKb` | {'int': 4785} |
| `chromeOtherPssKb` | {'int': 4785} |
| `chromeProcesses` | {'int': 4785} |
| `chromeProfiles` | {'int': 4785} |
| `chromeRendererMaxPssKb` | {'int': 4785} |
| `chromeRendererPssKb` | {'int': 4785} |
| `chromeRenderers` | {'int': 4785} |
| `chromeTabs` | {'int': 4785} |
| `chromeTabsProbedProfiles` | {'int': 4785} |
| `chromeUtilityPssKb` | {'int': 4785} |
| `desktopPssKb` | {'int': 4785} |
| `hostPssKb` | {'int': 4785} |
| `kind` | {'str': 4785} |
| `memAvailableKb` | {'int': 4785} |
| `memTotalKb` | {'int': 4785} |
| `otherPssKb` | {'int': 4785} |
| `processes` | {'int': 4785} |
| `pssFallbackProcesses` | {'int': 4785} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
