# sandbox_telemetry_parse — 2026-12-01 09:58:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2262394 lines=5007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4999 |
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
| `chromeBrowserPssKb` | {'int': 4999} |
| `chromeGpuPssKb` | {'int': 4999} |
| `chromeOtherPssKb` | {'int': 4999} |
| `chromeProcesses` | {'int': 4999} |
| `chromeProfiles` | {'int': 4999} |
| `chromeRendererMaxPssKb` | {'int': 4999} |
| `chromeRendererPssKb` | {'int': 4999} |
| `chromeRenderers` | {'int': 4999} |
| `chromeTabs` | {'int': 4999} |
| `chromeTabsProbedProfiles` | {'int': 4999} |
| `chromeUtilityPssKb` | {'int': 4999} |
| `desktopPssKb` | {'int': 4999} |
| `hostPssKb` | {'int': 4999} |
| `kind` | {'str': 4999} |
| `memAvailableKb` | {'int': 4999} |
| `memTotalKb` | {'int': 4999} |
| `otherPssKb` | {'int': 4999} |
| `processes` | {'int': 4999} |
| `pssFallbackProcesses` | {'int': 4999} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
