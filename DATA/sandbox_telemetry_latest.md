# sandbox_telemetry_parse — 2026-12-01 03:02:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2140764 lines=4738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4730 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4730} |
| `chromeGpuPssKb` | {'int': 4730} |
| `chromeOtherPssKb` | {'int': 4730} |
| `chromeProcesses` | {'int': 4730} |
| `chromeProfiles` | {'int': 4730} |
| `chromeRendererMaxPssKb` | {'int': 4730} |
| `chromeRendererPssKb` | {'int': 4730} |
| `chromeRenderers` | {'int': 4730} |
| `chromeTabs` | {'int': 4730} |
| `chromeTabsProbedProfiles` | {'int': 4730} |
| `chromeUtilityPssKb` | {'int': 4730} |
| `desktopPssKb` | {'int': 4730} |
| `hostPssKb` | {'int': 4730} |
| `kind` | {'str': 4730} |
| `memAvailableKb` | {'int': 4730} |
| `memTotalKb` | {'int': 4730} |
| `otherPssKb` | {'int': 4730} |
| `processes` | {'int': 4730} |
| `pssFallbackProcesses` | {'int': 4730} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
