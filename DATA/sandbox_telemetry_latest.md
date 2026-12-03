# sandbox_telemetry_parse — 2026-12-03 07:35:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=324648 lines=726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 716 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 716} |
| `chromeGpuPssKb` | {'int': 716} |
| `chromeOtherPssKb` | {'int': 716} |
| `chromeProcesses` | {'int': 716} |
| `chromeProfiles` | {'int': 716} |
| `chromeRendererMaxPssKb` | {'int': 716} |
| `chromeRendererPssKb` | {'int': 716} |
| `chromeRenderers` | {'int': 716} |
| `chromeTabs` | {'int': 716} |
| `chromeTabsProbedProfiles` | {'int': 716} |
| `chromeUtilityPssKb` | {'int': 716} |
| `desktopPssKb` | {'int': 716} |
| `hostPssKb` | {'int': 716} |
| `kind` | {'str': 716} |
| `memAvailableKb` | {'int': 716} |
| `memTotalKb` | {'int': 716} |
| `otherPssKb` | {'int': 716} |
| `processes` | {'int': 716} |
| `pssFallbackProcesses` | {'int': 716} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
