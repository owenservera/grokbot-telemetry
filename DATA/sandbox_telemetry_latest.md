# sandbox_telemetry_parse — 2026-11-30 18:29:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1981142 lines=4385
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4377 |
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
| `chromeBrowserPssKb` | {'int': 4377} |
| `chromeGpuPssKb` | {'int': 4377} |
| `chromeOtherPssKb` | {'int': 4377} |
| `chromeProcesses` | {'int': 4377} |
| `chromeProfiles` | {'int': 4377} |
| `chromeRendererMaxPssKb` | {'int': 4377} |
| `chromeRendererPssKb` | {'int': 4377} |
| `chromeRenderers` | {'int': 4377} |
| `chromeTabs` | {'int': 4377} |
| `chromeTabsProbedProfiles` | {'int': 4377} |
| `chromeUtilityPssKb` | {'int': 4377} |
| `desktopPssKb` | {'int': 4377} |
| `hostPssKb` | {'int': 4377} |
| `kind` | {'str': 4377} |
| `memAvailableKb` | {'int': 4377} |
| `memTotalKb` | {'int': 4377} |
| `otherPssKb` | {'int': 4377} |
| `processes` | {'int': 4377} |
| `pssFallbackProcesses` | {'int': 4377} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
