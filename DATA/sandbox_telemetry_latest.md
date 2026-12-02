# sandbox_telemetry_parse — 2026-12-02 14:42:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2811992 lines=6224
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6214 |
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
| `chromeBrowserPssKb` | {'int': 6214} |
| `chromeGpuPssKb` | {'int': 6214} |
| `chromeOtherPssKb` | {'int': 6214} |
| `chromeProcesses` | {'int': 6214} |
| `chromeProfiles` | {'int': 6214} |
| `chromeRendererMaxPssKb` | {'int': 6214} |
| `chromeRendererPssKb` | {'int': 6214} |
| `chromeRenderers` | {'int': 6214} |
| `chromeTabs` | {'int': 6214} |
| `chromeTabsProbedProfiles` | {'int': 6214} |
| `chromeUtilityPssKb` | {'int': 6214} |
| `desktopPssKb` | {'int': 6214} |
| `hostPssKb` | {'int': 6214} |
| `kind` | {'str': 6214} |
| `memAvailableKb` | {'int': 6214} |
| `memTotalKb` | {'int': 6214} |
| `otherPssKb` | {'int': 6214} |
| `processes` | {'int': 6214} |
| `pssFallbackProcesses` | {'int': 6214} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
