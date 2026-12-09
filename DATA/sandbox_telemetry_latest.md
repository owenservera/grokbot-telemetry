# sandbox_telemetry_parse — 2026-12-10 00:29:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3455899 lines=7652
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7636 |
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
| `chromeBrowserPssKb` | {'int': 7636} |
| `chromeGpuPssKb` | {'int': 7636} |
| `chromeOtherPssKb` | {'int': 7636} |
| `chromeProcesses` | {'int': 7636} |
| `chromeProfiles` | {'int': 7636} |
| `chromeRendererMaxPssKb` | {'int': 7636} |
| `chromeRendererPssKb` | {'int': 7636} |
| `chromeRenderers` | {'int': 7636} |
| `chromeTabs` | {'int': 7636} |
| `chromeTabsProbedProfiles` | {'int': 7636} |
| `chromeUtilityPssKb` | {'int': 7636} |
| `desktopPssKb` | {'int': 7636} |
| `hostPssKb` | {'int': 7636} |
| `kind` | {'str': 7636} |
| `memAvailableKb` | {'int': 7636} |
| `memTotalKb` | {'int': 7636} |
| `otherPssKb` | {'int': 7636} |
| `processes` | {'int': 7636} |
| `pssFallbackProcesses` | {'int': 7636} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
