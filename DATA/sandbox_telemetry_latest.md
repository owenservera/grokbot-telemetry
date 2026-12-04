# sandbox_telemetry_parse — 2026-12-04 18:29:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1003648 lines=2229
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2217 |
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
| `chromeBrowserPssKb` | {'int': 2217} |
| `chromeGpuPssKb` | {'int': 2217} |
| `chromeOtherPssKb` | {'int': 2217} |
| `chromeProcesses` | {'int': 2217} |
| `chromeProfiles` | {'int': 2217} |
| `chromeRendererMaxPssKb` | {'int': 2217} |
| `chromeRendererPssKb` | {'int': 2217} |
| `chromeRenderers` | {'int': 2217} |
| `chromeTabs` | {'int': 2217} |
| `chromeTabsProbedProfiles` | {'int': 2217} |
| `chromeUtilityPssKb` | {'int': 2217} |
| `desktopPssKb` | {'int': 2217} |
| `hostPssKb` | {'int': 2217} |
| `kind` | {'str': 2217} |
| `memAvailableKb` | {'int': 2217} |
| `memTotalKb` | {'int': 2217} |
| `otherPssKb` | {'int': 2217} |
| `processes` | {'int': 2217} |
| `pssFallbackProcesses` | {'int': 2217} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
