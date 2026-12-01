# sandbox_telemetry_parse — 2026-12-01 22:21:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2492282 lines=5517
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5507 |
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
| `chromeBrowserPssKb` | {'int': 5507} |
| `chromeGpuPssKb` | {'int': 5507} |
| `chromeOtherPssKb` | {'int': 5507} |
| `chromeProcesses` | {'int': 5507} |
| `chromeProfiles` | {'int': 5507} |
| `chromeRendererMaxPssKb` | {'int': 5507} |
| `chromeRendererPssKb` | {'int': 5507} |
| `chromeRenderers` | {'int': 5507} |
| `chromeTabs` | {'int': 5507} |
| `chromeTabsProbedProfiles` | {'int': 5507} |
| `chromeUtilityPssKb` | {'int': 5507} |
| `desktopPssKb` | {'int': 5507} |
| `hostPssKb` | {'int': 5507} |
| `kind` | {'str': 5507} |
| `memAvailableKb` | {'int': 5507} |
| `memTotalKb` | {'int': 5507} |
| `otherPssKb` | {'int': 5507} |
| `processes` | {'int': 5507} |
| `pssFallbackProcesses` | {'int': 5507} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
