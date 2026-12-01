# sandbox_telemetry_parse — 2026-12-01 01:57:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2118146 lines=4688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4680 |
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
| `chromeBrowserPssKb` | {'int': 4680} |
| `chromeGpuPssKb` | {'int': 4680} |
| `chromeOtherPssKb` | {'int': 4680} |
| `chromeProcesses` | {'int': 4680} |
| `chromeProfiles` | {'int': 4680} |
| `chromeRendererMaxPssKb` | {'int': 4680} |
| `chromeRendererPssKb` | {'int': 4680} |
| `chromeRenderers` | {'int': 4680} |
| `chromeTabs` | {'int': 4680} |
| `chromeTabsProbedProfiles` | {'int': 4680} |
| `chromeUtilityPssKb` | {'int': 4680} |
| `desktopPssKb` | {'int': 4680} |
| `hostPssKb` | {'int': 4680} |
| `kind` | {'str': 4680} |
| `memAvailableKb` | {'int': 4680} |
| `memTotalKb` | {'int': 4680} |
| `otherPssKb` | {'int': 4680} |
| `processes` | {'int': 4680} |
| `pssFallbackProcesses` | {'int': 4680} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
