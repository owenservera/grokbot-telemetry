# sandbox_telemetry_parse — 2026-12-10 13:37:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3727914 lines=8253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8237 |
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
| `chromeBrowserPssKb` | {'int': 8237} |
| `chromeGpuPssKb` | {'int': 8237} |
| `chromeOtherPssKb` | {'int': 8237} |
| `chromeProcesses` | {'int': 8237} |
| `chromeProfiles` | {'int': 8237} |
| `chromeRendererMaxPssKb` | {'int': 8237} |
| `chromeRendererPssKb` | {'int': 8237} |
| `chromeRenderers` | {'int': 8237} |
| `chromeTabs` | {'int': 8237} |
| `chromeTabsProbedProfiles` | {'int': 8237} |
| `chromeUtilityPssKb` | {'int': 8237} |
| `desktopPssKb` | {'int': 8237} |
| `hostPssKb` | {'int': 8237} |
| `kind` | {'str': 8237} |
| `memAvailableKb` | {'int': 8237} |
| `memTotalKb` | {'int': 8237} |
| `otherPssKb` | {'int': 8237} |
| `processes` | {'int': 8237} |
| `pssFallbackProcesses` | {'int': 8237} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
