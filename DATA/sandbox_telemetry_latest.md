# sandbox_telemetry_parse — 2026-12-04 19:54:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1028962 lines=2285
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2273 |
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
| `chromeBrowserPssKb` | {'int': 2273} |
| `chromeGpuPssKb` | {'int': 2273} |
| `chromeOtherPssKb` | {'int': 2273} |
| `chromeProcesses` | {'int': 2273} |
| `chromeProfiles` | {'int': 2273} |
| `chromeRendererMaxPssKb` | {'int': 2273} |
| `chromeRendererPssKb` | {'int': 2273} |
| `chromeRenderers` | {'int': 2273} |
| `chromeTabs` | {'int': 2273} |
| `chromeTabsProbedProfiles` | {'int': 2273} |
| `chromeUtilityPssKb` | {'int': 2273} |
| `desktopPssKb` | {'int': 2273} |
| `hostPssKb` | {'int': 2273} |
| `kind` | {'str': 2273} |
| `memAvailableKb` | {'int': 2273} |
| `memTotalKb` | {'int': 2273} |
| `otherPssKb` | {'int': 2273} |
| `processes` | {'int': 2273} |
| `pssFallbackProcesses` | {'int': 2273} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
