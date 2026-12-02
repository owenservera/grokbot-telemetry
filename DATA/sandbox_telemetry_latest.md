# sandbox_telemetry_parse — 2026-12-02 08:40:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2694410 lines=5964
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5954 |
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
| `chromeBrowserPssKb` | {'int': 5954} |
| `chromeGpuPssKb` | {'int': 5954} |
| `chromeOtherPssKb` | {'int': 5954} |
| `chromeProcesses` | {'int': 5954} |
| `chromeProfiles` | {'int': 5954} |
| `chromeRendererMaxPssKb` | {'int': 5954} |
| `chromeRendererPssKb` | {'int': 5954} |
| `chromeRenderers` | {'int': 5954} |
| `chromeTabs` | {'int': 5954} |
| `chromeTabsProbedProfiles` | {'int': 5954} |
| `chromeUtilityPssKb` | {'int': 5954} |
| `desktopPssKb` | {'int': 5954} |
| `hostPssKb` | {'int': 5954} |
| `kind` | {'str': 5954} |
| `memAvailableKb` | {'int': 5954} |
| `memTotalKb` | {'int': 5954} |
| `otherPssKb` | {'int': 5954} |
| `processes` | {'int': 5954} |
| `pssFallbackProcesses` | {'int': 5954} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
