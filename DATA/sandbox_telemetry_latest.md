# sandbox_telemetry_parse — 2026-12-09 23:58:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3445044 lines=7628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7612 |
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
| `chromeBrowserPssKb` | {'int': 7612} |
| `chromeGpuPssKb` | {'int': 7612} |
| `chromeOtherPssKb` | {'int': 7612} |
| `chromeProcesses` | {'int': 7612} |
| `chromeProfiles` | {'int': 7612} |
| `chromeRendererMaxPssKb` | {'int': 7612} |
| `chromeRendererPssKb` | {'int': 7612} |
| `chromeRenderers` | {'int': 7612} |
| `chromeTabs` | {'int': 7612} |
| `chromeTabsProbedProfiles` | {'int': 7612} |
| `chromeUtilityPssKb` | {'int': 7612} |
| `desktopPssKb` | {'int': 7612} |
| `hostPssKb` | {'int': 7612} |
| `kind` | {'str': 7612} |
| `memAvailableKb` | {'int': 7612} |
| `memTotalKb` | {'int': 7612} |
| `otherPssKb` | {'int': 7612} |
| `processes` | {'int': 7612} |
| `pssFallbackProcesses` | {'int': 7612} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
