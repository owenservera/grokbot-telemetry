# sandbox_telemetry_parse — 2026-12-02 08:28:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2691246 lines=5957
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5947 |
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
| `chromeBrowserPssKb` | {'int': 5947} |
| `chromeGpuPssKb` | {'int': 5947} |
| `chromeOtherPssKb` | {'int': 5947} |
| `chromeProcesses` | {'int': 5947} |
| `chromeProfiles` | {'int': 5947} |
| `chromeRendererMaxPssKb` | {'int': 5947} |
| `chromeRendererPssKb` | {'int': 5947} |
| `chromeRenderers` | {'int': 5947} |
| `chromeTabs` | {'int': 5947} |
| `chromeTabsProbedProfiles` | {'int': 5947} |
| `chromeUtilityPssKb` | {'int': 5947} |
| `desktopPssKb` | {'int': 5947} |
| `hostPssKb` | {'int': 5947} |
| `kind` | {'str': 5947} |
| `memAvailableKb` | {'int': 5947} |
| `memTotalKb` | {'int': 5947} |
| `otherPssKb` | {'int': 5947} |
| `processes` | {'int': 5947} |
| `pssFallbackProcesses` | {'int': 5947} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
