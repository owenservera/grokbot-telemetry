# sandbox_telemetry_parse — 2026-12-16 09:23:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3494851 lines=7641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3407 |
| `process_role_sample` | 3407 |
| `store_fuse_start` | 817 |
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
| `chromeBrowserPssKb` | {'int': 3407} |
| `chromeGpuPssKb` | {'int': 3407} |
| `chromeOtherPssKb` | {'int': 3407} |
| `chromeProcesses` | {'int': 3407} |
| `chromeProfiles` | {'int': 3407} |
| `chromeRendererMaxPssKb` | {'int': 3407} |
| `chromeRendererPssKb` | {'int': 3407} |
| `chromeRenderers` | {'int': 3407} |
| `chromeTabs` | {'int': 3407} |
| `chromeTabsProbedProfiles` | {'int': 3407} |
| `chromeUtilityPssKb` | {'int': 3407} |
| `desktopPssKb` | {'int': 3407} |
| `hostPssKb` | {'int': 3407} |
| `kind` | {'str': 3407} |
| `memAvailableKb` | {'int': 3407} |
| `memTotalKb` | {'int': 3407} |
| `otherPssKb` | {'int': 3407} |
| `processes` | {'int': 3407} |
| `pssFallbackProcesses` | {'int': 3407} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3407} |
| `boundedLogPssKb` | {'int': 3407} |
| `boxNodeOtherPssKb` | {'int': 3407} |
| `cookiePersistPssKb` | {'int': 3407} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3407} |
| `execDaemonWindowProcesses` | {'int': 3407} |
| `execDaemonWindowPssKb` | {'int': 3407} |
| `kind` | {'str': 3407} |
| `playwrightServerPssKb` | {'int': 3407} |
| `playwrightWorkerPssKb` | {'int': 3407} |
| `sandHostPssKb` | {'int': 3407} |
| `sessionSyncPssKb` | {'int': 3407} |
| `supervisorPssKb` | {'int': 3407} |
| `uaGovernorPssKb` | {'int': 3407} |
| `unrecognizedNodeProcesses` | {'int': 3407} |
| `unrecognizedNodePssKb` | {'int': 3407} |
| `webBotAuthPssKb` | {'int': 3407} |
| `windowRouterPssKb` | {'int': 3407} |
| `xfcePanelPssKb` | {'int': 3407} |
| `xvfbPssKb` | {'int': 3407} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 817} |
| `kind` | {'str': 817} |
| `source` | {'str': 817} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3407 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
