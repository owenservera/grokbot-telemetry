# sandbox_telemetry_parse — 2026-12-02 19:11:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=80413 lines=186
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 176 |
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
| `chromeBrowserPssKb` | {'int': 176} |
| `chromeGpuPssKb` | {'int': 176} |
| `chromeOtherPssKb` | {'int': 176} |
| `chromeProcesses` | {'int': 176} |
| `chromeProfiles` | {'int': 176} |
| `chromeRendererMaxPssKb` | {'int': 176} |
| `chromeRendererPssKb` | {'int': 176} |
| `chromeRenderers` | {'int': 176} |
| `chromeTabs` | {'int': 176} |
| `chromeTabsProbedProfiles` | {'int': 176} |
| `chromeUtilityPssKb` | {'int': 176} |
| `desktopPssKb` | {'int': 176} |
| `hostPssKb` | {'int': 176} |
| `kind` | {'str': 176} |
| `memAvailableKb` | {'int': 176} |
| `memTotalKb` | {'int': 176} |
| `otherPssKb` | {'int': 176} |
| `processes` | {'int': 176} |
| `pssFallbackProcesses` | {'int': 176} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
