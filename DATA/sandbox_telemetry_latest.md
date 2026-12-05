# sandbox_telemetry_parse — 2026-12-05 18:06:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1421455 lines=3153
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3141 |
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
| `chromeBrowserPssKb` | {'int': 3141} |
| `chromeGpuPssKb` | {'int': 3141} |
| `chromeOtherPssKb` | {'int': 3141} |
| `chromeProcesses` | {'int': 3141} |
| `chromeProfiles` | {'int': 3141} |
| `chromeRendererMaxPssKb` | {'int': 3141} |
| `chromeRendererPssKb` | {'int': 3141} |
| `chromeRenderers` | {'int': 3141} |
| `chromeTabs` | {'int': 3141} |
| `chromeTabsProbedProfiles` | {'int': 3141} |
| `chromeUtilityPssKb` | {'int': 3141} |
| `desktopPssKb` | {'int': 3141} |
| `hostPssKb` | {'int': 3141} |
| `kind` | {'str': 3141} |
| `memAvailableKb` | {'int': 3141} |
| `memTotalKb` | {'int': 3141} |
| `otherPssKb` | {'int': 3141} |
| `processes` | {'int': 3141} |
| `pssFallbackProcesses` | {'int': 3141} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
