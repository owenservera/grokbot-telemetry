# sandbox_telemetry_parse — 2026-12-04 20:09:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1034850 lines=2298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2286 |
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
| `chromeBrowserPssKb` | {'int': 2286} |
| `chromeGpuPssKb` | {'int': 2286} |
| `chromeOtherPssKb` | {'int': 2286} |
| `chromeProcesses` | {'int': 2286} |
| `chromeProfiles` | {'int': 2286} |
| `chromeRendererMaxPssKb` | {'int': 2286} |
| `chromeRendererPssKb` | {'int': 2286} |
| `chromeRenderers` | {'int': 2286} |
| `chromeTabs` | {'int': 2286} |
| `chromeTabsProbedProfiles` | {'int': 2286} |
| `chromeUtilityPssKb` | {'int': 2286} |
| `desktopPssKb` | {'int': 2286} |
| `hostPssKb` | {'int': 2286} |
| `kind` | {'str': 2286} |
| `memAvailableKb` | {'int': 2286} |
| `memTotalKb` | {'int': 2286} |
| `otherPssKb` | {'int': 2286} |
| `processes` | {'int': 2286} |
| `pssFallbackProcesses` | {'int': 2286} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
