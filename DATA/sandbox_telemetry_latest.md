# sandbox_telemetry_parse — 2026-12-04 23:09:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1090925 lines=2422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2410 |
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
| `chromeBrowserPssKb` | {'int': 2410} |
| `chromeGpuPssKb` | {'int': 2410} |
| `chromeOtherPssKb` | {'int': 2410} |
| `chromeProcesses` | {'int': 2410} |
| `chromeProfiles` | {'int': 2410} |
| `chromeRendererMaxPssKb` | {'int': 2410} |
| `chromeRendererPssKb` | {'int': 2410} |
| `chromeRenderers` | {'int': 2410} |
| `chromeTabs` | {'int': 2410} |
| `chromeTabsProbedProfiles` | {'int': 2410} |
| `chromeUtilityPssKb` | {'int': 2410} |
| `desktopPssKb` | {'int': 2410} |
| `hostPssKb` | {'int': 2410} |
| `kind` | {'str': 2410} |
| `memAvailableKb` | {'int': 2410} |
| `memTotalKb` | {'int': 2410} |
| `otherPssKb` | {'int': 2410} |
| `processes` | {'int': 2410} |
| `pssFallbackProcesses` | {'int': 2410} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
