# sandbox_telemetry_parse — 2026-12-10 00:59:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3465847 lines=7674
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7658 |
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
| `chromeBrowserPssKb` | {'int': 7658} |
| `chromeGpuPssKb` | {'int': 7658} |
| `chromeOtherPssKb` | {'int': 7658} |
| `chromeProcesses` | {'int': 7658} |
| `chromeProfiles` | {'int': 7658} |
| `chromeRendererMaxPssKb` | {'int': 7658} |
| `chromeRendererPssKb` | {'int': 7658} |
| `chromeRenderers` | {'int': 7658} |
| `chromeTabs` | {'int': 7658} |
| `chromeTabsProbedProfiles` | {'int': 7658} |
| `chromeUtilityPssKb` | {'int': 7658} |
| `desktopPssKb` | {'int': 7658} |
| `hostPssKb` | {'int': 7658} |
| `kind` | {'str': 7658} |
| `memAvailableKb` | {'int': 7658} |
| `memTotalKb` | {'int': 7658} |
| `otherPssKb` | {'int': 7658} |
| `processes` | {'int': 7658} |
| `pssFallbackProcesses` | {'int': 7658} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
