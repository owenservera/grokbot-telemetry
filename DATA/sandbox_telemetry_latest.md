# sandbox_telemetry_parse — 2026-12-10 14:56:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3755542 lines=8314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8298 |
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
| `chromeBrowserPssKb` | {'int': 8298} |
| `chromeGpuPssKb` | {'int': 8298} |
| `chromeOtherPssKb` | {'int': 8298} |
| `chromeProcesses` | {'int': 8298} |
| `chromeProfiles` | {'int': 8298} |
| `chromeRendererMaxPssKb` | {'int': 8298} |
| `chromeRendererPssKb` | {'int': 8298} |
| `chromeRenderers` | {'int': 8298} |
| `chromeTabs` | {'int': 8298} |
| `chromeTabsProbedProfiles` | {'int': 8298} |
| `chromeUtilityPssKb` | {'int': 8298} |
| `desktopPssKb` | {'int': 8298} |
| `hostPssKb` | {'int': 8298} |
| `kind` | {'str': 8298} |
| `memAvailableKb` | {'int': 8298} |
| `memTotalKb` | {'int': 8298} |
| `otherPssKb` | {'int': 8298} |
| `processes` | {'int': 8298} |
| `pssFallbackProcesses` | {'int': 8298} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
