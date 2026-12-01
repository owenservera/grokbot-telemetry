# sandbox_telemetry_parse — 2026-12-01 16:57:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2397770 lines=5308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5298 |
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
| `chromeBrowserPssKb` | {'int': 5298} |
| `chromeGpuPssKb` | {'int': 5298} |
| `chromeOtherPssKb` | {'int': 5298} |
| `chromeProcesses` | {'int': 5298} |
| `chromeProfiles` | {'int': 5298} |
| `chromeRendererMaxPssKb` | {'int': 5298} |
| `chromeRendererPssKb` | {'int': 5298} |
| `chromeRenderers` | {'int': 5298} |
| `chromeTabs` | {'int': 5298} |
| `chromeTabsProbedProfiles` | {'int': 5298} |
| `chromeUtilityPssKb` | {'int': 5298} |
| `desktopPssKb` | {'int': 5298} |
| `hostPssKb` | {'int': 5298} |
| `kind` | {'str': 5298} |
| `memAvailableKb` | {'int': 5298} |
| `memTotalKb` | {'int': 5298} |
| `otherPssKb` | {'int': 5298} |
| `processes` | {'int': 5298} |
| `pssFallbackProcesses` | {'int': 5298} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
