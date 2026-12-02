# sandbox_telemetry_parse — 2026-12-02 14:26:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2805197 lines=6209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6199 |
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
| `chromeBrowserPssKb` | {'int': 6199} |
| `chromeGpuPssKb` | {'int': 6199} |
| `chromeOtherPssKb` | {'int': 6199} |
| `chromeProcesses` | {'int': 6199} |
| `chromeProfiles` | {'int': 6199} |
| `chromeRendererMaxPssKb` | {'int': 6199} |
| `chromeRendererPssKb` | {'int': 6199} |
| `chromeRenderers` | {'int': 6199} |
| `chromeTabs` | {'int': 6199} |
| `chromeTabsProbedProfiles` | {'int': 6199} |
| `chromeUtilityPssKb` | {'int': 6199} |
| `desktopPssKb` | {'int': 6199} |
| `hostPssKb` | {'int': 6199} |
| `kind` | {'str': 6199} |
| `memAvailableKb` | {'int': 6199} |
| `memTotalKb` | {'int': 6199} |
| `otherPssKb` | {'int': 6199} |
| `processes` | {'int': 6199} |
| `pssFallbackProcesses` | {'int': 6199} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
