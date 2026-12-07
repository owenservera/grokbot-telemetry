# sandbox_telemetry_parse — 2026-12-08 00:11:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2486409 lines=5506
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5494 |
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
| `chromeBrowserPssKb` | {'int': 5494} |
| `chromeGpuPssKb` | {'int': 5494} |
| `chromeOtherPssKb` | {'int': 5494} |
| `chromeProcesses` | {'int': 5494} |
| `chromeProfiles` | {'int': 5494} |
| `chromeRendererMaxPssKb` | {'int': 5494} |
| `chromeRendererPssKb` | {'int': 5494} |
| `chromeRenderers` | {'int': 5494} |
| `chromeTabs` | {'int': 5494} |
| `chromeTabsProbedProfiles` | {'int': 5494} |
| `chromeUtilityPssKb` | {'int': 5494} |
| `desktopPssKb` | {'int': 5494} |
| `hostPssKb` | {'int': 5494} |
| `kind` | {'str': 5494} |
| `memAvailableKb` | {'int': 5494} |
| `memTotalKb` | {'int': 5494} |
| `otherPssKb` | {'int': 5494} |
| `processes` | {'int': 5494} |
| `pssFallbackProcesses` | {'int': 5494} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
