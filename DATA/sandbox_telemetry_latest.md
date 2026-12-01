# sandbox_telemetry_parse — 2026-12-01 12:08:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2305806 lines=5103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5095 |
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
| `chromeBrowserPssKb` | {'int': 5095} |
| `chromeGpuPssKb` | {'int': 5095} |
| `chromeOtherPssKb` | {'int': 5095} |
| `chromeProcesses` | {'int': 5095} |
| `chromeProfiles` | {'int': 5095} |
| `chromeRendererMaxPssKb` | {'int': 5095} |
| `chromeRendererPssKb` | {'int': 5095} |
| `chromeRenderers` | {'int': 5095} |
| `chromeTabs` | {'int': 5095} |
| `chromeTabsProbedProfiles` | {'int': 5095} |
| `chromeUtilityPssKb` | {'int': 5095} |
| `desktopPssKb` | {'int': 5095} |
| `hostPssKb` | {'int': 5095} |
| `kind` | {'str': 5095} |
| `memAvailableKb` | {'int': 5095} |
| `memTotalKb` | {'int': 5095} |
| `otherPssKb` | {'int': 5095} |
| `processes` | {'int': 5095} |
| `pssFallbackProcesses` | {'int': 5095} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
