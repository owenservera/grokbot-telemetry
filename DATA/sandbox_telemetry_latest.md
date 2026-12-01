# sandbox_telemetry_parse — 2026-12-01 06:37:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2202255 lines=4874
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4866 |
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
| `chromeBrowserPssKb` | {'int': 4866} |
| `chromeGpuPssKb` | {'int': 4866} |
| `chromeOtherPssKb` | {'int': 4866} |
| `chromeProcesses` | {'int': 4866} |
| `chromeProfiles` | {'int': 4866} |
| `chromeRendererMaxPssKb` | {'int': 4866} |
| `chromeRendererPssKb` | {'int': 4866} |
| `chromeRenderers` | {'int': 4866} |
| `chromeTabs` | {'int': 4866} |
| `chromeTabsProbedProfiles` | {'int': 4866} |
| `chromeUtilityPssKb` | {'int': 4866} |
| `desktopPssKb` | {'int': 4866} |
| `hostPssKb` | {'int': 4866} |
| `kind` | {'str': 4866} |
| `memAvailableKb` | {'int': 4866} |
| `memTotalKb` | {'int': 4866} |
| `otherPssKb` | {'int': 4866} |
| `processes` | {'int': 4866} |
| `pssFallbackProcesses` | {'int': 4866} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
