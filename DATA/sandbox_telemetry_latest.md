# sandbox_telemetry_parse — 2026-11-29 15:07:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1441722 lines=3193
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3185 |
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
| `chromeBrowserPssKb` | {'int': 3185} |
| `chromeGpuPssKb` | {'int': 3185} |
| `chromeOtherPssKb` | {'int': 3185} |
| `chromeProcesses` | {'int': 3185} |
| `chromeProfiles` | {'int': 3185} |
| `chromeRendererMaxPssKb` | {'int': 3185} |
| `chromeRendererPssKb` | {'int': 3185} |
| `chromeRenderers` | {'int': 3185} |
| `chromeTabs` | {'int': 3185} |
| `chromeTabsProbedProfiles` | {'int': 3185} |
| `chromeUtilityPssKb` | {'int': 3185} |
| `desktopPssKb` | {'int': 3185} |
| `hostPssKb` | {'int': 3185} |
| `kind` | {'str': 3185} |
| `memAvailableKb` | {'int': 3185} |
| `memTotalKb` | {'int': 3185} |
| `otherPssKb` | {'int': 3185} |
| `processes` | {'int': 3185} |
| `pssFallbackProcesses` | {'int': 3185} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
