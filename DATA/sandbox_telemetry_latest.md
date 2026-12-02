# sandbox_telemetry_parse — 2026-12-02 13:06:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2779426 lines=6152
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6142 |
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
| `chromeBrowserPssKb` | {'int': 6142} |
| `chromeGpuPssKb` | {'int': 6142} |
| `chromeOtherPssKb` | {'int': 6142} |
| `chromeProcesses` | {'int': 6142} |
| `chromeProfiles` | {'int': 6142} |
| `chromeRendererMaxPssKb` | {'int': 6142} |
| `chromeRendererPssKb` | {'int': 6142} |
| `chromeRenderers` | {'int': 6142} |
| `chromeTabs` | {'int': 6142} |
| `chromeTabsProbedProfiles` | {'int': 6142} |
| `chromeUtilityPssKb` | {'int': 6142} |
| `desktopPssKb` | {'int': 6142} |
| `hostPssKb` | {'int': 6142} |
| `kind` | {'str': 6142} |
| `memAvailableKb` | {'int': 6142} |
| `memTotalKb` | {'int': 6142} |
| `otherPssKb` | {'int': 6142} |
| `processes` | {'int': 6142} |
| `pssFallbackProcesses` | {'int': 6142} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
