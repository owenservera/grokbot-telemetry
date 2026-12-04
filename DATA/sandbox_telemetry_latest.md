# sandbox_telemetry_parse — 2026-12-04 17:22:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=979678 lines=2176
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2164 |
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
| `chromeBrowserPssKb` | {'int': 2164} |
| `chromeGpuPssKb` | {'int': 2164} |
| `chromeOtherPssKb` | {'int': 2164} |
| `chromeProcesses` | {'int': 2164} |
| `chromeProfiles` | {'int': 2164} |
| `chromeRendererMaxPssKb` | {'int': 2164} |
| `chromeRendererPssKb` | {'int': 2164} |
| `chromeRenderers` | {'int': 2164} |
| `chromeTabs` | {'int': 2164} |
| `chromeTabsProbedProfiles` | {'int': 2164} |
| `chromeUtilityPssKb` | {'int': 2164} |
| `desktopPssKb` | {'int': 2164} |
| `hostPssKb` | {'int': 2164} |
| `kind` | {'str': 2164} |
| `memAvailableKb` | {'int': 2164} |
| `memTotalKb` | {'int': 2164} |
| `otherPssKb` | {'int': 2164} |
| `processes` | {'int': 2164} |
| `pssFallbackProcesses` | {'int': 2164} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
