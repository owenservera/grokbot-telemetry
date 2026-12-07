# sandbox_telemetry_parse — 2026-12-07 20:51:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2418941 lines=5357
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5345 |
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
| `chromeBrowserPssKb` | {'int': 5345} |
| `chromeGpuPssKb` | {'int': 5345} |
| `chromeOtherPssKb` | {'int': 5345} |
| `chromeProcesses` | {'int': 5345} |
| `chromeProfiles` | {'int': 5345} |
| `chromeRendererMaxPssKb` | {'int': 5345} |
| `chromeRendererPssKb` | {'int': 5345} |
| `chromeRenderers` | {'int': 5345} |
| `chromeTabs` | {'int': 5345} |
| `chromeTabsProbedProfiles` | {'int': 5345} |
| `chromeUtilityPssKb` | {'int': 5345} |
| `desktopPssKb` | {'int': 5345} |
| `hostPssKb` | {'int': 5345} |
| `kind` | {'str': 5345} |
| `memAvailableKb` | {'int': 5345} |
| `memTotalKb` | {'int': 5345} |
| `otherPssKb` | {'int': 5345} |
| `processes` | {'int': 5345} |
| `pssFallbackProcesses` | {'int': 5345} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
