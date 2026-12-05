# sandbox_telemetry_parse — 2026-12-05 11:46:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1307947 lines=2902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2890 |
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
| `chromeBrowserPssKb` | {'int': 2890} |
| `chromeGpuPssKb` | {'int': 2890} |
| `chromeOtherPssKb` | {'int': 2890} |
| `chromeProcesses` | {'int': 2890} |
| `chromeProfiles` | {'int': 2890} |
| `chromeRendererMaxPssKb` | {'int': 2890} |
| `chromeRendererPssKb` | {'int': 2890} |
| `chromeRenderers` | {'int': 2890} |
| `chromeTabs` | {'int': 2890} |
| `chromeTabsProbedProfiles` | {'int': 2890} |
| `chromeUtilityPssKb` | {'int': 2890} |
| `desktopPssKb` | {'int': 2890} |
| `hostPssKb` | {'int': 2890} |
| `kind` | {'str': 2890} |
| `memAvailableKb` | {'int': 2890} |
| `memTotalKb` | {'int': 2890} |
| `otherPssKb` | {'int': 2890} |
| `processes` | {'int': 2890} |
| `pssFallbackProcesses` | {'int': 2890} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
