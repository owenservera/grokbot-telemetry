# sandbox_telemetry_parse — 2026-12-16 17:23:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3853230 lines=8400
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3757 |
| `process_role_sample` | 3757 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 3757} |
| `chromeGpuPssKb` | {'int': 3757} |
| `chromeOtherPssKb` | {'int': 3757} |
| `chromeProcesses` | {'int': 3757} |
| `chromeProfiles` | {'int': 3757} |
| `chromeRendererMaxPssKb` | {'int': 3757} |
| `chromeRendererPssKb` | {'int': 3757} |
| `chromeRenderers` | {'int': 3757} |
| `chromeTabs` | {'int': 3757} |
| `chromeTabsProbedProfiles` | {'int': 3757} |
| `chromeUtilityPssKb` | {'int': 3757} |
| `desktopPssKb` | {'int': 3757} |
| `hostPssKb` | {'int': 3757} |
| `kind` | {'str': 3757} |
| `memAvailableKb` | {'int': 3757} |
| `memTotalKb` | {'int': 3757} |
| `otherPssKb` | {'int': 3757} |
| `processes` | {'int': 3757} |
| `pssFallbackProcesses` | {'int': 3757} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3757} |
| `boundedLogPssKb` | {'int': 3757} |
| `boxNodeOtherPssKb` | {'int': 3757} |
| `cookiePersistPssKb` | {'int': 3757} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3757} |
| `execDaemonWindowProcesses` | {'int': 3757} |
| `execDaemonWindowPssKb` | {'int': 3757} |
| `kind` | {'str': 3757} |
| `playwrightServerPssKb` | {'int': 3757} |
| `playwrightWorkerPssKb` | {'int': 3757} |
| `sandHostPssKb` | {'int': 3757} |
| `sessionSyncPssKb` | {'int': 3757} |
| `supervisorPssKb` | {'int': 3757} |
| `uaGovernorPssKb` | {'int': 3757} |
| `unrecognizedNodeProcesses` | {'int': 3757} |
| `unrecognizedNodePssKb` | {'int': 3757} |
| `webBotAuthPssKb` | {'int': 3757} |
| `windowRouterPssKb` | {'int': 3757} |
| `xfcePanelPssKb` | {'int': 3757} |
| `xvfbPssKb` | {'int': 3757} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3757 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
