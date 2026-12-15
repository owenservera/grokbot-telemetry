# sandbox_telemetry_parse — 2026-12-15 19:19:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2881571 lines=6320
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2810 |
| `process_role_sample` | 2810 |
| `store_fuse_start` | 690 |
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
| `chromeBrowserPssKb` | {'int': 2810} |
| `chromeGpuPssKb` | {'int': 2810} |
| `chromeOtherPssKb` | {'int': 2810} |
| `chromeProcesses` | {'int': 2810} |
| `chromeProfiles` | {'int': 2810} |
| `chromeRendererMaxPssKb` | {'int': 2810} |
| `chromeRendererPssKb` | {'int': 2810} |
| `chromeRenderers` | {'int': 2810} |
| `chromeTabs` | {'int': 2810} |
| `chromeTabsProbedProfiles` | {'int': 2810} |
| `chromeUtilityPssKb` | {'int': 2810} |
| `desktopPssKb` | {'int': 2810} |
| `hostPssKb` | {'int': 2810} |
| `kind` | {'str': 2810} |
| `memAvailableKb` | {'int': 2810} |
| `memTotalKb` | {'int': 2810} |
| `otherPssKb` | {'int': 2810} |
| `processes` | {'int': 2810} |
| `pssFallbackProcesses` | {'int': 2810} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2810} |
| `boundedLogPssKb` | {'int': 2810} |
| `boxNodeOtherPssKb` | {'int': 2810} |
| `cookiePersistPssKb` | {'int': 2810} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2810} |
| `execDaemonWindowProcesses` | {'int': 2810} |
| `execDaemonWindowPssKb` | {'int': 2810} |
| `kind` | {'str': 2810} |
| `playwrightServerPssKb` | {'int': 2810} |
| `playwrightWorkerPssKb` | {'int': 2810} |
| `sandHostPssKb` | {'int': 2810} |
| `sessionSyncPssKb` | {'int': 2810} |
| `supervisorPssKb` | {'int': 2810} |
| `uaGovernorPssKb` | {'int': 2810} |
| `unrecognizedNodeProcesses` | {'int': 2810} |
| `unrecognizedNodePssKb` | {'int': 2810} |
| `webBotAuthPssKb` | {'int': 2810} |
| `windowRouterPssKb` | {'int': 2810} |
| `xfcePanelPssKb` | {'int': 2810} |
| `xvfbPssKb` | {'int': 2810} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 690} |
| `kind` | {'str': 690} |
| `source` | {'str': 690} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2810 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
