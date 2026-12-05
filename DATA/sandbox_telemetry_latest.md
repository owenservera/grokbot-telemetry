# sandbox_telemetry_parse — 2026-12-05 07:11:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1229728 lines=2729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2717 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2717} |
| `chromeGpuPssKb` | {'int': 2717} |
| `chromeOtherPssKb` | {'int': 2717} |
| `chromeProcesses` | {'int': 2717} |
| `chromeProfiles` | {'int': 2717} |
| `chromeRendererMaxPssKb` | {'int': 2717} |
| `chromeRendererPssKb` | {'int': 2717} |
| `chromeRenderers` | {'int': 2717} |
| `chromeTabs` | {'int': 2717} |
| `chromeTabsProbedProfiles` | {'int': 2717} |
| `chromeUtilityPssKb` | {'int': 2717} |
| `desktopPssKb` | {'int': 2717} |
| `hostPssKb` | {'int': 2717} |
| `kind` | {'str': 2717} |
| `memAvailableKb` | {'int': 2717} |
| `memTotalKb` | {'int': 2717} |
| `otherPssKb` | {'int': 2717} |
| `processes` | {'int': 2717} |
| `pssFallbackProcesses` | {'int': 2717} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
