# sandbox_telemetry_parse — 2026-12-06 22:54:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1971972 lines=4370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4358 |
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
| `chromeBrowserPssKb` | {'int': 4358} |
| `chromeGpuPssKb` | {'int': 4358} |
| `chromeOtherPssKb` | {'int': 4358} |
| `chromeProcesses` | {'int': 4358} |
| `chromeProfiles` | {'int': 4358} |
| `chromeRendererMaxPssKb` | {'int': 4358} |
| `chromeRendererPssKb` | {'int': 4358} |
| `chromeRenderers` | {'int': 4358} |
| `chromeTabs` | {'int': 4358} |
| `chromeTabsProbedProfiles` | {'int': 4358} |
| `chromeUtilityPssKb` | {'int': 4358} |
| `desktopPssKb` | {'int': 4358} |
| `hostPssKb` | {'int': 4358} |
| `kind` | {'str': 4358} |
| `memAvailableKb` | {'int': 4358} |
| `memTotalKb` | {'int': 4358} |
| `otherPssKb` | {'int': 4358} |
| `processes` | {'int': 4358} |
| `pssFallbackProcesses` | {'int': 4358} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
