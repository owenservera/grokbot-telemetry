# sandbox_telemetry_parse — 2026-12-07 15:34:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2317511 lines=5133
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5121 |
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
| `chromeBrowserPssKb` | {'int': 5121} |
| `chromeGpuPssKb` | {'int': 5121} |
| `chromeOtherPssKb` | {'int': 5121} |
| `chromeProcesses` | {'int': 5121} |
| `chromeProfiles` | {'int': 5121} |
| `chromeRendererMaxPssKb` | {'int': 5121} |
| `chromeRendererPssKb` | {'int': 5121} |
| `chromeRenderers` | {'int': 5121} |
| `chromeTabs` | {'int': 5121} |
| `chromeTabsProbedProfiles` | {'int': 5121} |
| `chromeUtilityPssKb` | {'int': 5121} |
| `desktopPssKb` | {'int': 5121} |
| `hostPssKb` | {'int': 5121} |
| `kind` | {'str': 5121} |
| `memAvailableKb` | {'int': 5121} |
| `memTotalKb` | {'int': 5121} |
| `otherPssKb` | {'int': 5121} |
| `processes` | {'int': 5121} |
| `pssFallbackProcesses` | {'int': 5121} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
