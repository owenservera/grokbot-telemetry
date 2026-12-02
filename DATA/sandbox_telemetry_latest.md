# sandbox_telemetry_parse — 2026-12-02 18:39:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=71825 lines=167
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 157 |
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
| `chromeBrowserPssKb` | {'int': 157} |
| `chromeGpuPssKb` | {'int': 157} |
| `chromeOtherPssKb` | {'int': 157} |
| `chromeProcesses` | {'int': 157} |
| `chromeProfiles` | {'int': 157} |
| `chromeRendererMaxPssKb` | {'int': 157} |
| `chromeRendererPssKb` | {'int': 157} |
| `chromeRenderers` | {'int': 157} |
| `chromeTabs` | {'int': 157} |
| `chromeTabsProbedProfiles` | {'int': 157} |
| `chromeUtilityPssKb` | {'int': 157} |
| `desktopPssKb` | {'int': 157} |
| `hostPssKb` | {'int': 157} |
| `kind` | {'str': 157} |
| `memAvailableKb` | {'int': 157} |
| `memTotalKb` | {'int': 157} |
| `otherPssKb` | {'int': 157} |
| `processes` | {'int': 157} |
| `pssFallbackProcesses` | {'int': 157} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
