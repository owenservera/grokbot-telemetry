# sandbox_telemetry_parse — 2026-12-10 15:33:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3768677 lines=8343
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8327 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8327} |
| `chromeGpuPssKb` | {'int': 8327} |
| `chromeOtherPssKb` | {'int': 8327} |
| `chromeProcesses` | {'int': 8327} |
| `chromeProfiles` | {'int': 8327} |
| `chromeRendererMaxPssKb` | {'int': 8327} |
| `chromeRendererPssKb` | {'int': 8327} |
| `chromeRenderers` | {'int': 8327} |
| `chromeTabs` | {'int': 8327} |
| `chromeTabsProbedProfiles` | {'int': 8327} |
| `chromeUtilityPssKb` | {'int': 8327} |
| `desktopPssKb` | {'int': 8327} |
| `hostPssKb` | {'int': 8327} |
| `kind` | {'str': 8327} |
| `memAvailableKb` | {'int': 8327} |
| `memTotalKb` | {'int': 8327} |
| `otherPssKb` | {'int': 8327} |
| `processes` | {'int': 8327} |
| `pssFallbackProcesses` | {'int': 8327} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
