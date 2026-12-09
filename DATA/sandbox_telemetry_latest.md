# sandbox_telemetry_parse — 2026-12-09 06:33:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3102790 lines=6870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6856 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6856} |
| `chromeGpuPssKb` | {'int': 6856} |
| `chromeOtherPssKb` | {'int': 6856} |
| `chromeProcesses` | {'int': 6856} |
| `chromeProfiles` | {'int': 6856} |
| `chromeRendererMaxPssKb` | {'int': 6856} |
| `chromeRendererPssKb` | {'int': 6856} |
| `chromeRenderers` | {'int': 6856} |
| `chromeTabs` | {'int': 6856} |
| `chromeTabsProbedProfiles` | {'int': 6856} |
| `chromeUtilityPssKb` | {'int': 6856} |
| `desktopPssKb` | {'int': 6856} |
| `hostPssKb` | {'int': 6856} |
| `kind` | {'str': 6856} |
| `memAvailableKb` | {'int': 6856} |
| `memTotalKb` | {'int': 6856} |
| `otherPssKb` | {'int': 6856} |
| `processes` | {'int': 6856} |
| `pssFallbackProcesses` | {'int': 6856} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
