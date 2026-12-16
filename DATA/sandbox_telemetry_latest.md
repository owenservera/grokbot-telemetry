# sandbox_telemetry_parse — 2026-12-16 13:02:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3645689 lines=7964
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3554 |
| `process_role_sample` | 3554 |
| `store_fuse_start` | 846 |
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
| `chromeBrowserPssKb` | {'int': 3554} |
| `chromeGpuPssKb` | {'int': 3554} |
| `chromeOtherPssKb` | {'int': 3554} |
| `chromeProcesses` | {'int': 3554} |
| `chromeProfiles` | {'int': 3554} |
| `chromeRendererMaxPssKb` | {'int': 3554} |
| `chromeRendererPssKb` | {'int': 3554} |
| `chromeRenderers` | {'int': 3554} |
| `chromeTabs` | {'int': 3554} |
| `chromeTabsProbedProfiles` | {'int': 3554} |
| `chromeUtilityPssKb` | {'int': 3554} |
| `desktopPssKb` | {'int': 3554} |
| `hostPssKb` | {'int': 3554} |
| `kind` | {'str': 3554} |
| `memAvailableKb` | {'int': 3554} |
| `memTotalKb` | {'int': 3554} |
| `otherPssKb` | {'int': 3554} |
| `processes` | {'int': 3554} |
| `pssFallbackProcesses` | {'int': 3554} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3554} |
| `boundedLogPssKb` | {'int': 3554} |
| `boxNodeOtherPssKb` | {'int': 3554} |
| `cookiePersistPssKb` | {'int': 3554} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3554} |
| `execDaemonWindowProcesses` | {'int': 3554} |
| `execDaemonWindowPssKb` | {'int': 3554} |
| `kind` | {'str': 3554} |
| `playwrightServerPssKb` | {'int': 3554} |
| `playwrightWorkerPssKb` | {'int': 3554} |
| `sandHostPssKb` | {'int': 3554} |
| `sessionSyncPssKb` | {'int': 3554} |
| `supervisorPssKb` | {'int': 3554} |
| `uaGovernorPssKb` | {'int': 3554} |
| `unrecognizedNodeProcesses` | {'int': 3554} |
| `unrecognizedNodePssKb` | {'int': 3554} |
| `webBotAuthPssKb` | {'int': 3554} |
| `windowRouterPssKb` | {'int': 3554} |
| `xfcePanelPssKb` | {'int': 3554} |
| `xvfbPssKb` | {'int': 3554} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 846} |
| `kind` | {'str': 846} |
| `source` | {'str': 846} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3554 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
