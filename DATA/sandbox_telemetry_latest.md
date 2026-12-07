# sandbox_telemetry_parse — 2026-12-07 16:37:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2336061 lines=5174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5162 |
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
| `chromeBrowserPssKb` | {'int': 5162} |
| `chromeGpuPssKb` | {'int': 5162} |
| `chromeOtherPssKb` | {'int': 5162} |
| `chromeProcesses` | {'int': 5162} |
| `chromeProfiles` | {'int': 5162} |
| `chromeRendererMaxPssKb` | {'int': 5162} |
| `chromeRendererPssKb` | {'int': 5162} |
| `chromeRenderers` | {'int': 5162} |
| `chromeTabs` | {'int': 5162} |
| `chromeTabsProbedProfiles` | {'int': 5162} |
| `chromeUtilityPssKb` | {'int': 5162} |
| `desktopPssKb` | {'int': 5162} |
| `hostPssKb` | {'int': 5162} |
| `kind` | {'str': 5162} |
| `memAvailableKb` | {'int': 5162} |
| `memTotalKb` | {'int': 5162} |
| `otherPssKb` | {'int': 5162} |
| `processes` | {'int': 5162} |
| `pssFallbackProcesses` | {'int': 5162} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
