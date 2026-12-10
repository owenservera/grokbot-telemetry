# sandbox_telemetry_parse — 2026-12-10 01:56:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3484386 lines=7715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7699 |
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
| `chromeBrowserPssKb` | {'int': 7699} |
| `chromeGpuPssKb` | {'int': 7699} |
| `chromeOtherPssKb` | {'int': 7699} |
| `chromeProcesses` | {'int': 7699} |
| `chromeProfiles` | {'int': 7699} |
| `chromeRendererMaxPssKb` | {'int': 7699} |
| `chromeRendererPssKb` | {'int': 7699} |
| `chromeRenderers` | {'int': 7699} |
| `chromeTabs` | {'int': 7699} |
| `chromeTabsProbedProfiles` | {'int': 7699} |
| `chromeUtilityPssKb` | {'int': 7699} |
| `desktopPssKb` | {'int': 7699} |
| `hostPssKb` | {'int': 7699} |
| `kind` | {'str': 7699} |
| `memAvailableKb` | {'int': 7699} |
| `memTotalKb` | {'int': 7699} |
| `otherPssKb` | {'int': 7699} |
| `processes` | {'int': 7699} |
| `pssFallbackProcesses` | {'int': 7699} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
