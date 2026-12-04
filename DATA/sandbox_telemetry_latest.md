# sandbox_telemetry_parse — 2026-12-04 19:48:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1025796 lines=2278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2266 |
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
| `chromeBrowserPssKb` | {'int': 2266} |
| `chromeGpuPssKb` | {'int': 2266} |
| `chromeOtherPssKb` | {'int': 2266} |
| `chromeProcesses` | {'int': 2266} |
| `chromeProfiles` | {'int': 2266} |
| `chromeRendererMaxPssKb` | {'int': 2266} |
| `chromeRendererPssKb` | {'int': 2266} |
| `chromeRenderers` | {'int': 2266} |
| `chromeTabs` | {'int': 2266} |
| `chromeTabsProbedProfiles` | {'int': 2266} |
| `chromeUtilityPssKb` | {'int': 2266} |
| `desktopPssKb` | {'int': 2266} |
| `hostPssKb` | {'int': 2266} |
| `kind` | {'str': 2266} |
| `memAvailableKb` | {'int': 2266} |
| `memTotalKb` | {'int': 2266} |
| `otherPssKb` | {'int': 2266} |
| `processes` | {'int': 2266} |
| `pssFallbackProcesses` | {'int': 2266} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
