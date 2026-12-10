# sandbox_telemetry_parse — 2026-12-10 02:19:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3492074 lines=7732
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7716 |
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
| `chromeBrowserPssKb` | {'int': 7716} |
| `chromeGpuPssKb` | {'int': 7716} |
| `chromeOtherPssKb` | {'int': 7716} |
| `chromeProcesses` | {'int': 7716} |
| `chromeProfiles` | {'int': 7716} |
| `chromeRendererMaxPssKb` | {'int': 7716} |
| `chromeRendererPssKb` | {'int': 7716} |
| `chromeRenderers` | {'int': 7716} |
| `chromeTabs` | {'int': 7716} |
| `chromeTabsProbedProfiles` | {'int': 7716} |
| `chromeUtilityPssKb` | {'int': 7716} |
| `desktopPssKb` | {'int': 7716} |
| `hostPssKb` | {'int': 7716} |
| `kind` | {'str': 7716} |
| `memAvailableKb` | {'int': 7716} |
| `memTotalKb` | {'int': 7716} |
| `otherPssKb` | {'int': 7716} |
| `processes` | {'int': 7716} |
| `pssFallbackProcesses` | {'int': 7716} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
