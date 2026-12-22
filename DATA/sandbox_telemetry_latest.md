# sandbox_telemetry_parse — 2026-12-22 03:33:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7196932 lines=15606
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7023 |
| `process_role_sample` | 7023 |
| `store_fuse_start` | 1548 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7023} |
| `chromeGpuPssKb` | {'int': 7023} |
| `chromeOtherPssKb` | {'int': 7023} |
| `chromeProcesses` | {'int': 7023} |
| `chromeProfiles` | {'int': 7023} |
| `chromeRendererMaxPssKb` | {'int': 7023} |
| `chromeRendererPssKb` | {'int': 7023} |
| `chromeRenderers` | {'int': 7023} |
| `chromeTabs` | {'int': 7023} |
| `chromeTabsProbedProfiles` | {'int': 7023} |
| `chromeUtilityPssKb` | {'int': 7023} |
| `desktopPssKb` | {'int': 7023} |
| `hostPssKb` | {'int': 7023} |
| `kind` | {'str': 7023} |
| `memAvailableKb` | {'int': 7023} |
| `memTotalKb` | {'int': 7023} |
| `otherPssKb` | {'int': 7023} |
| `processes` | {'int': 7023} |
| `pssFallbackProcesses` | {'int': 7023} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7023} |
| `boundedLogPssKb` | {'int': 7023} |
| `boxNodeOtherPssKb` | {'int': 7023} |
| `cookiePersistPssKb` | {'int': 7023} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7023} |
| `execDaemonWindowProcesses` | {'int': 7023} |
| `execDaemonWindowPssKb` | {'int': 7023} |
| `kind` | {'str': 7023} |
| `playwrightServerPssKb` | {'int': 7023} |
| `playwrightWorkerPssKb` | {'int': 7023} |
| `sandHostPssKb` | {'int': 7023} |
| `sessionSyncPssKb` | {'int': 7023} |
| `supervisorPssKb` | {'int': 7023} |
| `uaGovernorPssKb` | {'int': 7023} |
| `unrecognizedNodeProcesses` | {'int': 7023} |
| `unrecognizedNodePssKb` | {'int': 7023} |
| `webBotAuthPssKb` | {'int': 7023} |
| `windowRouterPssKb` | {'int': 7023} |
| `xfcePanelPssKb` | {'int': 7023} |
| `xvfbPssKb` | {'int': 7023} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1548} |
| `kind` | {'str': 1548} |
| `source` | {'str': 1548} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7023 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
