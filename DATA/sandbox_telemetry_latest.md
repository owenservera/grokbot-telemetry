# sandbox_telemetry_parse — 2026-12-01 16:31:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2392334 lines=5296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5286 |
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
| `chromeBrowserPssKb` | {'int': 5286} |
| `chromeGpuPssKb` | {'int': 5286} |
| `chromeOtherPssKb` | {'int': 5286} |
| `chromeProcesses` | {'int': 5286} |
| `chromeProfiles` | {'int': 5286} |
| `chromeRendererMaxPssKb` | {'int': 5286} |
| `chromeRendererPssKb` | {'int': 5286} |
| `chromeRenderers` | {'int': 5286} |
| `chromeTabs` | {'int': 5286} |
| `chromeTabsProbedProfiles` | {'int': 5286} |
| `chromeUtilityPssKb` | {'int': 5286} |
| `desktopPssKb` | {'int': 5286} |
| `hostPssKb` | {'int': 5286} |
| `kind` | {'str': 5286} |
| `memAvailableKb` | {'int': 5286} |
| `memTotalKb` | {'int': 5286} |
| `otherPssKb` | {'int': 5286} |
| `processes` | {'int': 5286} |
| `pssFallbackProcesses` | {'int': 5286} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
