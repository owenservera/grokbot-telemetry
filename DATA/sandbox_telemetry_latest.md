# sandbox_telemetry_parse — 2026-12-03 18:26:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=532704 lines=1186
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1176 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1176} |
| `chromeGpuPssKb` | {'int': 1176} |
| `chromeOtherPssKb` | {'int': 1176} |
| `chromeProcesses` | {'int': 1176} |
| `chromeProfiles` | {'int': 1176} |
| `chromeRendererMaxPssKb` | {'int': 1176} |
| `chromeRendererPssKb` | {'int': 1176} |
| `chromeRenderers` | {'int': 1176} |
| `chromeTabs` | {'int': 1176} |
| `chromeTabsProbedProfiles` | {'int': 1176} |
| `chromeUtilityPssKb` | {'int': 1176} |
| `desktopPssKb` | {'int': 1176} |
| `hostPssKb` | {'int': 1176} |
| `kind` | {'str': 1176} |
| `memAvailableKb` | {'int': 1176} |
| `memTotalKb` | {'int': 1176} |
| `otherPssKb` | {'int': 1176} |
| `processes` | {'int': 1176} |
| `pssFallbackProcesses` | {'int': 1176} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
