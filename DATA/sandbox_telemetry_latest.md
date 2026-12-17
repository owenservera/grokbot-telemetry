# sandbox_telemetry_parse — 2026-12-17 15:39:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4881200 lines=10601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4759 |
| `process_role_sample` | 4759 |
| `store_fuse_start` | 1073 |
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
| `chromeBrowserPssKb` | {'int': 4759} |
| `chromeGpuPssKb` | {'int': 4759} |
| `chromeOtherPssKb` | {'int': 4759} |
| `chromeProcesses` | {'int': 4759} |
| `chromeProfiles` | {'int': 4759} |
| `chromeRendererMaxPssKb` | {'int': 4759} |
| `chromeRendererPssKb` | {'int': 4759} |
| `chromeRenderers` | {'int': 4759} |
| `chromeTabs` | {'int': 4759} |
| `chromeTabsProbedProfiles` | {'int': 4759} |
| `chromeUtilityPssKb` | {'int': 4759} |
| `desktopPssKb` | {'int': 4759} |
| `hostPssKb` | {'int': 4759} |
| `kind` | {'str': 4759} |
| `memAvailableKb` | {'int': 4759} |
| `memTotalKb` | {'int': 4759} |
| `otherPssKb` | {'int': 4759} |
| `processes` | {'int': 4759} |
| `pssFallbackProcesses` | {'int': 4759} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4759} |
| `boundedLogPssKb` | {'int': 4759} |
| `boxNodeOtherPssKb` | {'int': 4759} |
| `cookiePersistPssKb` | {'int': 4759} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4759} |
| `execDaemonWindowProcesses` | {'int': 4759} |
| `execDaemonWindowPssKb` | {'int': 4759} |
| `kind` | {'str': 4759} |
| `playwrightServerPssKb` | {'int': 4759} |
| `playwrightWorkerPssKb` | {'int': 4759} |
| `sandHostPssKb` | {'int': 4759} |
| `sessionSyncPssKb` | {'int': 4759} |
| `supervisorPssKb` | {'int': 4759} |
| `uaGovernorPssKb` | {'int': 4759} |
| `unrecognizedNodeProcesses` | {'int': 4759} |
| `unrecognizedNodePssKb` | {'int': 4759} |
| `webBotAuthPssKb` | {'int': 4759} |
| `windowRouterPssKb` | {'int': 4759} |
| `xfcePanelPssKb` | {'int': 4759} |
| `xvfbPssKb` | {'int': 4759} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1073} |
| `kind` | {'str': 1073} |
| `source` | {'str': 1073} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4759 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
