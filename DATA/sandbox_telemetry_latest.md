# sandbox_telemetry_parse — 2026-12-10 10:59:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3675374 lines=8137
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8121 |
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
| `chromeBrowserPssKb` | {'int': 8121} |
| `chromeGpuPssKb` | {'int': 8121} |
| `chromeOtherPssKb` | {'int': 8121} |
| `chromeProcesses` | {'int': 8121} |
| `chromeProfiles` | {'int': 8121} |
| `chromeRendererMaxPssKb` | {'int': 8121} |
| `chromeRendererPssKb` | {'int': 8121} |
| `chromeRenderers` | {'int': 8121} |
| `chromeTabs` | {'int': 8121} |
| `chromeTabsProbedProfiles` | {'int': 8121} |
| `chromeUtilityPssKb` | {'int': 8121} |
| `desktopPssKb` | {'int': 8121} |
| `hostPssKb` | {'int': 8121} |
| `kind` | {'str': 8121} |
| `memAvailableKb` | {'int': 8121} |
| `memTotalKb` | {'int': 8121} |
| `otherPssKb` | {'int': 8121} |
| `processes` | {'int': 8121} |
| `pssFallbackProcesses` | {'int': 8121} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
