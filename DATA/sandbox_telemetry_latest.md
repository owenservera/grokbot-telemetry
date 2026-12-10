# sandbox_telemetry_parse — 2026-12-10 13:39:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3728820 lines=8255
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8239 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8239} |
| `chromeGpuPssKb` | {'int': 8239} |
| `chromeOtherPssKb` | {'int': 8239} |
| `chromeProcesses` | {'int': 8239} |
| `chromeProfiles` | {'int': 8239} |
| `chromeRendererMaxPssKb` | {'int': 8239} |
| `chromeRendererPssKb` | {'int': 8239} |
| `chromeRenderers` | {'int': 8239} |
| `chromeTabs` | {'int': 8239} |
| `chromeTabsProbedProfiles` | {'int': 8239} |
| `chromeUtilityPssKb` | {'int': 8239} |
| `desktopPssKb` | {'int': 8239} |
| `hostPssKb` | {'int': 8239} |
| `kind` | {'str': 8239} |
| `memAvailableKb` | {'int': 8239} |
| `memTotalKb` | {'int': 8239} |
| `otherPssKb` | {'int': 8239} |
| `processes` | {'int': 8239} |
| `pssFallbackProcesses` | {'int': 8239} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
