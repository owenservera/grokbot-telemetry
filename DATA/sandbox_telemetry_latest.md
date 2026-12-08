# sandbox_telemetry_parse — 2026-12-08 15:34:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2812669 lines=6227
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6215 |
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
| `chromeBrowserPssKb` | {'int': 6215} |
| `chromeGpuPssKb` | {'int': 6215} |
| `chromeOtherPssKb` | {'int': 6215} |
| `chromeProcesses` | {'int': 6215} |
| `chromeProfiles` | {'int': 6215} |
| `chromeRendererMaxPssKb` | {'int': 6215} |
| `chromeRendererPssKb` | {'int': 6215} |
| `chromeRenderers` | {'int': 6215} |
| `chromeTabs` | {'int': 6215} |
| `chromeTabsProbedProfiles` | {'int': 6215} |
| `chromeUtilityPssKb` | {'int': 6215} |
| `desktopPssKb` | {'int': 6215} |
| `hostPssKb` | {'int': 6215} |
| `kind` | {'str': 6215} |
| `memAvailableKb` | {'int': 6215} |
| `memTotalKb` | {'int': 6215} |
| `otherPssKb` | {'int': 6215} |
| `processes` | {'int': 6215} |
| `pssFallbackProcesses` | {'int': 6215} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
