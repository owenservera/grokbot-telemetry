# sandbox_telemetry_parse — 2026-12-05 02:34:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1152408 lines=2558
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2546 |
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
| `chromeBrowserPssKb` | {'int': 2546} |
| `chromeGpuPssKb` | {'int': 2546} |
| `chromeOtherPssKb` | {'int': 2546} |
| `chromeProcesses` | {'int': 2546} |
| `chromeProfiles` | {'int': 2546} |
| `chromeRendererMaxPssKb` | {'int': 2546} |
| `chromeRendererPssKb` | {'int': 2546} |
| `chromeRenderers` | {'int': 2546} |
| `chromeTabs` | {'int': 2546} |
| `chromeTabsProbedProfiles` | {'int': 2546} |
| `chromeUtilityPssKb` | {'int': 2546} |
| `desktopPssKb` | {'int': 2546} |
| `hostPssKb` | {'int': 2546} |
| `kind` | {'str': 2546} |
| `memAvailableKb` | {'int': 2546} |
| `memTotalKb` | {'int': 2546} |
| `otherPssKb` | {'int': 2546} |
| `processes` | {'int': 2546} |
| `pssFallbackProcesses` | {'int': 2546} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
