# sandbox_telemetry_parse — 2026-12-17 11:48:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4706349 lines=10221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4589 |
| `process_role_sample` | 4589 |
| `store_fuse_start` | 1033 |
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
| `chromeBrowserPssKb` | {'int': 4589} |
| `chromeGpuPssKb` | {'int': 4589} |
| `chromeOtherPssKb` | {'int': 4589} |
| `chromeProcesses` | {'int': 4589} |
| `chromeProfiles` | {'int': 4589} |
| `chromeRendererMaxPssKb` | {'int': 4589} |
| `chromeRendererPssKb` | {'int': 4589} |
| `chromeRenderers` | {'int': 4589} |
| `chromeTabs` | {'int': 4589} |
| `chromeTabsProbedProfiles` | {'int': 4589} |
| `chromeUtilityPssKb` | {'int': 4589} |
| `desktopPssKb` | {'int': 4589} |
| `hostPssKb` | {'int': 4589} |
| `kind` | {'str': 4589} |
| `memAvailableKb` | {'int': 4589} |
| `memTotalKb` | {'int': 4589} |
| `otherPssKb` | {'int': 4589} |
| `processes` | {'int': 4589} |
| `pssFallbackProcesses` | {'int': 4589} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4589} |
| `boundedLogPssKb` | {'int': 4589} |
| `boxNodeOtherPssKb` | {'int': 4589} |
| `cookiePersistPssKb` | {'int': 4589} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4589} |
| `execDaemonWindowProcesses` | {'int': 4589} |
| `execDaemonWindowPssKb` | {'int': 4589} |
| `kind` | {'str': 4589} |
| `playwrightServerPssKb` | {'int': 4589} |
| `playwrightWorkerPssKb` | {'int': 4589} |
| `sandHostPssKb` | {'int': 4589} |
| `sessionSyncPssKb` | {'int': 4589} |
| `supervisorPssKb` | {'int': 4589} |
| `uaGovernorPssKb` | {'int': 4589} |
| `unrecognizedNodeProcesses` | {'int': 4589} |
| `unrecognizedNodePssKb` | {'int': 4589} |
| `webBotAuthPssKb` | {'int': 4589} |
| `windowRouterPssKb` | {'int': 4589} |
| `xfcePanelPssKb` | {'int': 4589} |
| `xvfbPssKb` | {'int': 4589} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1033} |
| `kind` | {'str': 1033} |
| `source` | {'str': 1033} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4589 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
