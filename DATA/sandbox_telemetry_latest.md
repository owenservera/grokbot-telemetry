# sandbox_telemetry_parse — 2026-12-16 02:57:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3216402 lines=7041
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3136 |
| `process_role_sample` | 3136 |
| `store_fuse_start` | 759 |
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
| `chromeBrowserPssKb` | {'int': 3136} |
| `chromeGpuPssKb` | {'int': 3136} |
| `chromeOtherPssKb` | {'int': 3136} |
| `chromeProcesses` | {'int': 3136} |
| `chromeProfiles` | {'int': 3136} |
| `chromeRendererMaxPssKb` | {'int': 3136} |
| `chromeRendererPssKb` | {'int': 3136} |
| `chromeRenderers` | {'int': 3136} |
| `chromeTabs` | {'int': 3136} |
| `chromeTabsProbedProfiles` | {'int': 3136} |
| `chromeUtilityPssKb` | {'int': 3136} |
| `desktopPssKb` | {'int': 3136} |
| `hostPssKb` | {'int': 3136} |
| `kind` | {'str': 3136} |
| `memAvailableKb` | {'int': 3136} |
| `memTotalKb` | {'int': 3136} |
| `otherPssKb` | {'int': 3136} |
| `processes` | {'int': 3136} |
| `pssFallbackProcesses` | {'int': 3136} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3136} |
| `boundedLogPssKb` | {'int': 3136} |
| `boxNodeOtherPssKb` | {'int': 3136} |
| `cookiePersistPssKb` | {'int': 3136} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3136} |
| `execDaemonWindowProcesses` | {'int': 3136} |
| `execDaemonWindowPssKb` | {'int': 3136} |
| `kind` | {'str': 3136} |
| `playwrightServerPssKb` | {'int': 3136} |
| `playwrightWorkerPssKb` | {'int': 3136} |
| `sandHostPssKb` | {'int': 3136} |
| `sessionSyncPssKb` | {'int': 3136} |
| `supervisorPssKb` | {'int': 3136} |
| `uaGovernorPssKb` | {'int': 3136} |
| `unrecognizedNodeProcesses` | {'int': 3136} |
| `unrecognizedNodePssKb` | {'int': 3136} |
| `webBotAuthPssKb` | {'int': 3136} |
| `windowRouterPssKb` | {'int': 3136} |
| `xfcePanelPssKb` | {'int': 3136} |
| `xvfbPssKb` | {'int': 3136} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 759} |
| `kind` | {'str': 759} |
| `source` | {'str': 759} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3136 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
