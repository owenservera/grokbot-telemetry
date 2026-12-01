# sandbox_telemetry_parse — 2026-12-01 18:01:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2418591 lines=5354
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5344 |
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
| `chromeBrowserPssKb` | {'int': 5344} |
| `chromeGpuPssKb` | {'int': 5344} |
| `chromeOtherPssKb` | {'int': 5344} |
| `chromeProcesses` | {'int': 5344} |
| `chromeProfiles` | {'int': 5344} |
| `chromeRendererMaxPssKb` | {'int': 5344} |
| `chromeRendererPssKb` | {'int': 5344} |
| `chromeRenderers` | {'int': 5344} |
| `chromeTabs` | {'int': 5344} |
| `chromeTabsProbedProfiles` | {'int': 5344} |
| `chromeUtilityPssKb` | {'int': 5344} |
| `desktopPssKb` | {'int': 5344} |
| `hostPssKb` | {'int': 5344} |
| `kind` | {'str': 5344} |
| `memAvailableKb` | {'int': 5344} |
| `memTotalKb` | {'int': 5344} |
| `otherPssKb` | {'int': 5344} |
| `processes` | {'int': 5344} |
| `pssFallbackProcesses` | {'int': 5344} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
