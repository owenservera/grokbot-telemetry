# sandbox_telemetry_parse — 2026-12-06 13:47:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1790990 lines=3970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3958 |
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
| `chromeBrowserPssKb` | {'int': 3958} |
| `chromeGpuPssKb` | {'int': 3958} |
| `chromeOtherPssKb` | {'int': 3958} |
| `chromeProcesses` | {'int': 3958} |
| `chromeProfiles` | {'int': 3958} |
| `chromeRendererMaxPssKb` | {'int': 3958} |
| `chromeRendererPssKb` | {'int': 3958} |
| `chromeRenderers` | {'int': 3958} |
| `chromeTabs` | {'int': 3958} |
| `chromeTabsProbedProfiles` | {'int': 3958} |
| `chromeUtilityPssKb` | {'int': 3958} |
| `desktopPssKb` | {'int': 3958} |
| `hostPssKb` | {'int': 3958} |
| `kind` | {'str': 3958} |
| `memAvailableKb` | {'int': 3958} |
| `memTotalKb` | {'int': 3958} |
| `otherPssKb` | {'int': 3958} |
| `processes` | {'int': 3958} |
| `pssFallbackProcesses` | {'int': 3958} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
