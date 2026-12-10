# sandbox_telemetry_parse — 2026-12-10 05:45:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3569412 lines=7903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7887 |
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
| `chromeBrowserPssKb` | {'int': 7887} |
| `chromeGpuPssKb` | {'int': 7887} |
| `chromeOtherPssKb` | {'int': 7887} |
| `chromeProcesses` | {'int': 7887} |
| `chromeProfiles` | {'int': 7887} |
| `chromeRendererMaxPssKb` | {'int': 7887} |
| `chromeRendererPssKb` | {'int': 7887} |
| `chromeRenderers` | {'int': 7887} |
| `chromeTabs` | {'int': 7887} |
| `chromeTabsProbedProfiles` | {'int': 7887} |
| `chromeUtilityPssKb` | {'int': 7887} |
| `desktopPssKb` | {'int': 7887} |
| `hostPssKb` | {'int': 7887} |
| `kind` | {'str': 7887} |
| `memAvailableKb` | {'int': 7887} |
| `memTotalKb` | {'int': 7887} |
| `otherPssKb` | {'int': 7887} |
| `processes` | {'int': 7887} |
| `pssFallbackProcesses` | {'int': 7887} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
