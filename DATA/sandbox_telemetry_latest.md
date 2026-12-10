# sandbox_telemetry_parse — 2026-12-10 19:45:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3854871 lines=8535
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8517 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8517} |
| `chromeGpuPssKb` | {'int': 8517} |
| `chromeOtherPssKb` | {'int': 8517} |
| `chromeProcesses` | {'int': 8517} |
| `chromeProfiles` | {'int': 8517} |
| `chromeRendererMaxPssKb` | {'int': 8517} |
| `chromeRendererPssKb` | {'int': 8517} |
| `chromeRenderers` | {'int': 8517} |
| `chromeTabs` | {'int': 8517} |
| `chromeTabsProbedProfiles` | {'int': 8517} |
| `chromeUtilityPssKb` | {'int': 8517} |
| `desktopPssKb` | {'int': 8517} |
| `hostPssKb` | {'int': 8517} |
| `kind` | {'str': 8517} |
| `memAvailableKb` | {'int': 8517} |
| `memTotalKb` | {'int': 8517} |
| `otherPssKb` | {'int': 8517} |
| `processes` | {'int': 8517} |
| `pssFallbackProcesses` | {'int': 8517} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
