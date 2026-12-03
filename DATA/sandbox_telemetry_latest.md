# sandbox_telemetry_parse — 2026-12-03 19:14:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=547172 lines=1218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1208 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1208} |
| `chromeGpuPssKb` | {'int': 1208} |
| `chromeOtherPssKb` | {'int': 1208} |
| `chromeProcesses` | {'int': 1208} |
| `chromeProfiles` | {'int': 1208} |
| `chromeRendererMaxPssKb` | {'int': 1208} |
| `chromeRendererPssKb` | {'int': 1208} |
| `chromeRenderers` | {'int': 1208} |
| `chromeTabs` | {'int': 1208} |
| `chromeTabsProbedProfiles` | {'int': 1208} |
| `chromeUtilityPssKb` | {'int': 1208} |
| `desktopPssKb` | {'int': 1208} |
| `hostPssKb` | {'int': 1208} |
| `kind` | {'str': 1208} |
| `memAvailableKb` | {'int': 1208} |
| `memTotalKb` | {'int': 1208} |
| `otherPssKb` | {'int': 1208} |
| `processes` | {'int': 1208} |
| `pssFallbackProcesses` | {'int': 1208} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
