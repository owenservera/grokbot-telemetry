# sandbox_telemetry_parse — 2026-12-10 06:55:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3594305 lines=7958
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7942 |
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
| `chromeBrowserPssKb` | {'int': 7942} |
| `chromeGpuPssKb` | {'int': 7942} |
| `chromeOtherPssKb` | {'int': 7942} |
| `chromeProcesses` | {'int': 7942} |
| `chromeProfiles` | {'int': 7942} |
| `chromeRendererMaxPssKb` | {'int': 7942} |
| `chromeRendererPssKb` | {'int': 7942} |
| `chromeRenderers` | {'int': 7942} |
| `chromeTabs` | {'int': 7942} |
| `chromeTabsProbedProfiles` | {'int': 7942} |
| `chromeUtilityPssKb` | {'int': 7942} |
| `desktopPssKb` | {'int': 7942} |
| `hostPssKb` | {'int': 7942} |
| `kind` | {'str': 7942} |
| `memAvailableKb` | {'int': 7942} |
| `memTotalKb` | {'int': 7942} |
| `otherPssKb` | {'int': 7942} |
| `processes` | {'int': 7942} |
| `pssFallbackProcesses` | {'int': 7942} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
