# sandbox_telemetry_parse — 2026-12-08 18:38:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2866236 lines=6347
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6333 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6333} |
| `chromeGpuPssKb` | {'int': 6333} |
| `chromeOtherPssKb` | {'int': 6333} |
| `chromeProcesses` | {'int': 6333} |
| `chromeProfiles` | {'int': 6333} |
| `chromeRendererMaxPssKb` | {'int': 6333} |
| `chromeRendererPssKb` | {'int': 6333} |
| `chromeRenderers` | {'int': 6333} |
| `chromeTabs` | {'int': 6333} |
| `chromeTabsProbedProfiles` | {'int': 6333} |
| `chromeUtilityPssKb` | {'int': 6333} |
| `desktopPssKb` | {'int': 6333} |
| `hostPssKb` | {'int': 6333} |
| `kind` | {'str': 6333} |
| `memAvailableKb` | {'int': 6333} |
| `memTotalKb` | {'int': 6333} |
| `otherPssKb` | {'int': 6333} |
| `processes` | {'int': 6333} |
| `pssFallbackProcesses` | {'int': 6333} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
