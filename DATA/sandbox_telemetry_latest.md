# sandbox_telemetry_parse — 2026-12-08 09:25:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2689178 lines=5954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5942 |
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
| `chromeBrowserPssKb` | {'int': 5942} |
| `chromeGpuPssKb` | {'int': 5942} |
| `chromeOtherPssKb` | {'int': 5942} |
| `chromeProcesses` | {'int': 5942} |
| `chromeProfiles` | {'int': 5942} |
| `chromeRendererMaxPssKb` | {'int': 5942} |
| `chromeRendererPssKb` | {'int': 5942} |
| `chromeRenderers` | {'int': 5942} |
| `chromeTabs` | {'int': 5942} |
| `chromeTabsProbedProfiles` | {'int': 5942} |
| `chromeUtilityPssKb` | {'int': 5942} |
| `desktopPssKb` | {'int': 5942} |
| `hostPssKb` | {'int': 5942} |
| `kind` | {'str': 5942} |
| `memAvailableKb` | {'int': 5942} |
| `memTotalKb` | {'int': 5942} |
| `otherPssKb` | {'int': 5942} |
| `processes` | {'int': 5942} |
| `pssFallbackProcesses` | {'int': 5942} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
