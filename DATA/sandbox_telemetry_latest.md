# sandbox_telemetry_parse — 2026-12-10 09:02:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3637785 lines=8054
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8038 |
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
| `chromeBrowserPssKb` | {'int': 8038} |
| `chromeGpuPssKb` | {'int': 8038} |
| `chromeOtherPssKb` | {'int': 8038} |
| `chromeProcesses` | {'int': 8038} |
| `chromeProfiles` | {'int': 8038} |
| `chromeRendererMaxPssKb` | {'int': 8038} |
| `chromeRendererPssKb` | {'int': 8038} |
| `chromeRenderers` | {'int': 8038} |
| `chromeTabs` | {'int': 8038} |
| `chromeTabsProbedProfiles` | {'int': 8038} |
| `chromeUtilityPssKb` | {'int': 8038} |
| `desktopPssKb` | {'int': 8038} |
| `hostPssKb` | {'int': 8038} |
| `kind` | {'str': 8038} |
| `memAvailableKb` | {'int': 8038} |
| `memTotalKb` | {'int': 8038} |
| `otherPssKb` | {'int': 8038} |
| `processes` | {'int': 8038} |
| `pssFallbackProcesses` | {'int': 8038} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
