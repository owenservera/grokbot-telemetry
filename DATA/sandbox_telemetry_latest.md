# sandbox_telemetry_parse — 2026-12-08 19:33:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2886156 lines=6391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6377 |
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
| `chromeBrowserPssKb` | {'int': 6377} |
| `chromeGpuPssKb` | {'int': 6377} |
| `chromeOtherPssKb` | {'int': 6377} |
| `chromeProcesses` | {'int': 6377} |
| `chromeProfiles` | {'int': 6377} |
| `chromeRendererMaxPssKb` | {'int': 6377} |
| `chromeRendererPssKb` | {'int': 6377} |
| `chromeRenderers` | {'int': 6377} |
| `chromeTabs` | {'int': 6377} |
| `chromeTabsProbedProfiles` | {'int': 6377} |
| `chromeUtilityPssKb` | {'int': 6377} |
| `desktopPssKb` | {'int': 6377} |
| `hostPssKb` | {'int': 6377} |
| `kind` | {'str': 6377} |
| `memAvailableKb` | {'int': 6377} |
| `memTotalKb` | {'int': 6377} |
| `otherPssKb` | {'int': 6377} |
| `processes` | {'int': 6377} |
| `pssFallbackProcesses` | {'int': 6377} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
