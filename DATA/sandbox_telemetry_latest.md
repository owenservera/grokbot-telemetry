# sandbox_telemetry_parse — 2026-12-05 18:39:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1433221 lines=3179
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3167 |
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
| `chromeBrowserPssKb` | {'int': 3167} |
| `chromeGpuPssKb` | {'int': 3167} |
| `chromeOtherPssKb` | {'int': 3167} |
| `chromeProcesses` | {'int': 3167} |
| `chromeProfiles` | {'int': 3167} |
| `chromeRendererMaxPssKb` | {'int': 3167} |
| `chromeRendererPssKb` | {'int': 3167} |
| `chromeRenderers` | {'int': 3167} |
| `chromeTabs` | {'int': 3167} |
| `chromeTabsProbedProfiles` | {'int': 3167} |
| `chromeUtilityPssKb` | {'int': 3167} |
| `desktopPssKb` | {'int': 3167} |
| `hostPssKb` | {'int': 3167} |
| `kind` | {'str': 3167} |
| `memAvailableKb` | {'int': 3167} |
| `memTotalKb` | {'int': 3167} |
| `otherPssKb` | {'int': 3167} |
| `processes` | {'int': 3167} |
| `pssFallbackProcesses` | {'int': 3167} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
