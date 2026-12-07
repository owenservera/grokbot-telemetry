# sandbox_telemetry_parse — 2026-12-08 00:05:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2484597 lines=5502
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5490 |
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
| `chromeBrowserPssKb` | {'int': 5490} |
| `chromeGpuPssKb` | {'int': 5490} |
| `chromeOtherPssKb` | {'int': 5490} |
| `chromeProcesses` | {'int': 5490} |
| `chromeProfiles` | {'int': 5490} |
| `chromeRendererMaxPssKb` | {'int': 5490} |
| `chromeRendererPssKb` | {'int': 5490} |
| `chromeRenderers` | {'int': 5490} |
| `chromeTabs` | {'int': 5490} |
| `chromeTabsProbedProfiles` | {'int': 5490} |
| `chromeUtilityPssKb` | {'int': 5490} |
| `desktopPssKb` | {'int': 5490} |
| `hostPssKb` | {'int': 5490} |
| `kind` | {'str': 5490} |
| `memAvailableKb` | {'int': 5490} |
| `memTotalKb` | {'int': 5490} |
| `otherPssKb` | {'int': 5490} |
| `processes` | {'int': 5490} |
| `pssFallbackProcesses` | {'int': 5490} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
