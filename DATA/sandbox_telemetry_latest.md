# sandbox_telemetry_parse — 2026-12-01 12:00:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2303998 lines=5099
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5091 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 5091} |
| `chromeGpuPssKb` | {'int': 5091} |
| `chromeOtherPssKb` | {'int': 5091} |
| `chromeProcesses` | {'int': 5091} |
| `chromeProfiles` | {'int': 5091} |
| `chromeRendererMaxPssKb` | {'int': 5091} |
| `chromeRendererPssKb` | {'int': 5091} |
| `chromeRenderers` | {'int': 5091} |
| `chromeTabs` | {'int': 5091} |
| `chromeTabsProbedProfiles` | {'int': 5091} |
| `chromeUtilityPssKb` | {'int': 5091} |
| `desktopPssKb` | {'int': 5091} |
| `hostPssKb` | {'int': 5091} |
| `kind` | {'str': 5091} |
| `memAvailableKb` | {'int': 5091} |
| `memTotalKb` | {'int': 5091} |
| `otherPssKb` | {'int': 5091} |
| `processes` | {'int': 5091} |
| `pssFallbackProcesses` | {'int': 5091} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
