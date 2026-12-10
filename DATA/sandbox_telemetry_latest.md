# sandbox_telemetry_parse — 2026-12-10 18:06:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3819544 lines=8457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8439 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8439} |
| `chromeGpuPssKb` | {'int': 8439} |
| `chromeOtherPssKb` | {'int': 8439} |
| `chromeProcesses` | {'int': 8439} |
| `chromeProfiles` | {'int': 8439} |
| `chromeRendererMaxPssKb` | {'int': 8439} |
| `chromeRendererPssKb` | {'int': 8439} |
| `chromeRenderers` | {'int': 8439} |
| `chromeTabs` | {'int': 8439} |
| `chromeTabsProbedProfiles` | {'int': 8439} |
| `chromeUtilityPssKb` | {'int': 8439} |
| `desktopPssKb` | {'int': 8439} |
| `hostPssKb` | {'int': 8439} |
| `kind` | {'str': 8439} |
| `memAvailableKb` | {'int': 8439} |
| `memTotalKb` | {'int': 8439} |
| `otherPssKb` | {'int': 8439} |
| `processes` | {'int': 8439} |
| `pssFallbackProcesses` | {'int': 8439} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
