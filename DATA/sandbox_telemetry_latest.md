# sandbox_telemetry_parse — 2026-12-04 15:48:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=948924 lines=2108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2096 |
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
| `chromeBrowserPssKb` | {'int': 2096} |
| `chromeGpuPssKb` | {'int': 2096} |
| `chromeOtherPssKb` | {'int': 2096} |
| `chromeProcesses` | {'int': 2096} |
| `chromeProfiles` | {'int': 2096} |
| `chromeRendererMaxPssKb` | {'int': 2096} |
| `chromeRendererPssKb` | {'int': 2096} |
| `chromeRenderers` | {'int': 2096} |
| `chromeTabs` | {'int': 2096} |
| `chromeTabsProbedProfiles` | {'int': 2096} |
| `chromeUtilityPssKb` | {'int': 2096} |
| `desktopPssKb` | {'int': 2096} |
| `hostPssKb` | {'int': 2096} |
| `kind` | {'str': 2096} |
| `memAvailableKb` | {'int': 2096} |
| `memTotalKb` | {'int': 2096} |
| `otherPssKb` | {'int': 2096} |
| `processes` | {'int': 2096} |
| `pssFallbackProcesses` | {'int': 2096} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
