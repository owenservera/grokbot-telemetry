# sandbox_telemetry_parse — 2026-12-09 16:27:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3302874 lines=7314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7298 |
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
| `chromeBrowserPssKb` | {'int': 7298} |
| `chromeGpuPssKb` | {'int': 7298} |
| `chromeOtherPssKb` | {'int': 7298} |
| `chromeProcesses` | {'int': 7298} |
| `chromeProfiles` | {'int': 7298} |
| `chromeRendererMaxPssKb` | {'int': 7298} |
| `chromeRendererPssKb` | {'int': 7298} |
| `chromeRenderers` | {'int': 7298} |
| `chromeTabs` | {'int': 7298} |
| `chromeTabsProbedProfiles` | {'int': 7298} |
| `chromeUtilityPssKb` | {'int': 7298} |
| `desktopPssKb` | {'int': 7298} |
| `hostPssKb` | {'int': 7298} |
| `kind` | {'str': 7298} |
| `memAvailableKb` | {'int': 7298} |
| `memTotalKb` | {'int': 7298} |
| `otherPssKb` | {'int': 7298} |
| `processes` | {'int': 7298} |
| `pssFallbackProcesses` | {'int': 7298} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
