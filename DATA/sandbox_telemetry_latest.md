# sandbox_telemetry_parse — 2026-12-10 17:23:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3806413 lines=8428
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8410 |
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
| `chromeBrowserPssKb` | {'int': 8410} |
| `chromeGpuPssKb` | {'int': 8410} |
| `chromeOtherPssKb` | {'int': 8410} |
| `chromeProcesses` | {'int': 8410} |
| `chromeProfiles` | {'int': 8410} |
| `chromeRendererMaxPssKb` | {'int': 8410} |
| `chromeRendererPssKb` | {'int': 8410} |
| `chromeRenderers` | {'int': 8410} |
| `chromeTabs` | {'int': 8410} |
| `chromeTabsProbedProfiles` | {'int': 8410} |
| `chromeUtilityPssKb` | {'int': 8410} |
| `desktopPssKb` | {'int': 8410} |
| `hostPssKb` | {'int': 8410} |
| `kind` | {'str': 8410} |
| `memAvailableKb` | {'int': 8410} |
| `memTotalKb` | {'int': 8410} |
| `otherPssKb` | {'int': 8410} |
| `processes` | {'int': 8410} |
| `pssFallbackProcesses` | {'int': 8410} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
