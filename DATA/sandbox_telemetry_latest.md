# sandbox_telemetry_parse — 2026-12-10 00:33:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3457255 lines=7655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7639 |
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
| `chromeBrowserPssKb` | {'int': 7639} |
| `chromeGpuPssKb` | {'int': 7639} |
| `chromeOtherPssKb` | {'int': 7639} |
| `chromeProcesses` | {'int': 7639} |
| `chromeProfiles` | {'int': 7639} |
| `chromeRendererMaxPssKb` | {'int': 7639} |
| `chromeRendererPssKb` | {'int': 7639} |
| `chromeRenderers` | {'int': 7639} |
| `chromeTabs` | {'int': 7639} |
| `chromeTabsProbedProfiles` | {'int': 7639} |
| `chromeUtilityPssKb` | {'int': 7639} |
| `desktopPssKb` | {'int': 7639} |
| `hostPssKb` | {'int': 7639} |
| `kind` | {'str': 7639} |
| `memAvailableKb` | {'int': 7639} |
| `memTotalKb` | {'int': 7639} |
| `otherPssKb` | {'int': 7639} |
| `processes` | {'int': 7639} |
| `pssFallbackProcesses` | {'int': 7639} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
