# sandbox_telemetry_parse — 2026-12-11 00:11:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3945455 lines=8735
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8717 |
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
| `chromeBrowserPssKb` | {'int': 8717} |
| `chromeGpuPssKb` | {'int': 8717} |
| `chromeOtherPssKb` | {'int': 8717} |
| `chromeProcesses` | {'int': 8717} |
| `chromeProfiles` | {'int': 8717} |
| `chromeRendererMaxPssKb` | {'int': 8717} |
| `chromeRendererPssKb` | {'int': 8717} |
| `chromeRenderers` | {'int': 8717} |
| `chromeTabs` | {'int': 8717} |
| `chromeTabsProbedProfiles` | {'int': 8717} |
| `chromeUtilityPssKb` | {'int': 8717} |
| `desktopPssKb` | {'int': 8717} |
| `hostPssKb` | {'int': 8717} |
| `kind` | {'str': 8717} |
| `memAvailableKb` | {'int': 8717} |
| `memTotalKb` | {'int': 8717} |
| `otherPssKb` | {'int': 8717} |
| `processes` | {'int': 8717} |
| `pssFallbackProcesses` | {'int': 8717} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
