# sandbox_telemetry_parse — 2026-12-10 12:06:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3700287 lines=8192
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8176 |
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
| `chromeBrowserPssKb` | {'int': 8176} |
| `chromeGpuPssKb` | {'int': 8176} |
| `chromeOtherPssKb` | {'int': 8176} |
| `chromeProcesses` | {'int': 8176} |
| `chromeProfiles` | {'int': 8176} |
| `chromeRendererMaxPssKb` | {'int': 8176} |
| `chromeRendererPssKb` | {'int': 8176} |
| `chromeRenderers` | {'int': 8176} |
| `chromeTabs` | {'int': 8176} |
| `chromeTabsProbedProfiles` | {'int': 8176} |
| `chromeUtilityPssKb` | {'int': 8176} |
| `desktopPssKb` | {'int': 8176} |
| `hostPssKb` | {'int': 8176} |
| `kind` | {'str': 8176} |
| `memAvailableKb` | {'int': 8176} |
| `memTotalKb` | {'int': 8176} |
| `otherPssKb` | {'int': 8176} |
| `processes` | {'int': 8176} |
| `pssFallbackProcesses` | {'int': 8176} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
