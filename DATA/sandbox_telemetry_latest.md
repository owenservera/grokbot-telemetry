# sandbox_telemetry_parse — 2026-12-18 14:55:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5888599 lines=12775
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5743 |
| `process_role_sample` | 5743 |
| `store_fuse_start` | 1279 |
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
| `chromeBrowserPssKb` | {'int': 5743} |
| `chromeGpuPssKb` | {'int': 5743} |
| `chromeOtherPssKb` | {'int': 5743} |
| `chromeProcesses` | {'int': 5743} |
| `chromeProfiles` | {'int': 5743} |
| `chromeRendererMaxPssKb` | {'int': 5743} |
| `chromeRendererPssKb` | {'int': 5743} |
| `chromeRenderers` | {'int': 5743} |
| `chromeTabs` | {'int': 5743} |
| `chromeTabsProbedProfiles` | {'int': 5743} |
| `chromeUtilityPssKb` | {'int': 5743} |
| `desktopPssKb` | {'int': 5743} |
| `hostPssKb` | {'int': 5743} |
| `kind` | {'str': 5743} |
| `memAvailableKb` | {'int': 5743} |
| `memTotalKb` | {'int': 5743} |
| `otherPssKb` | {'int': 5743} |
| `processes` | {'int': 5743} |
| `pssFallbackProcesses` | {'int': 5743} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5743} |
| `boundedLogPssKb` | {'int': 5743} |
| `boxNodeOtherPssKb` | {'int': 5743} |
| `cookiePersistPssKb` | {'int': 5743} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5743} |
| `execDaemonWindowProcesses` | {'int': 5743} |
| `execDaemonWindowPssKb` | {'int': 5743} |
| `kind` | {'str': 5743} |
| `playwrightServerPssKb` | {'int': 5743} |
| `playwrightWorkerPssKb` | {'int': 5743} |
| `sandHostPssKb` | {'int': 5743} |
| `sessionSyncPssKb` | {'int': 5743} |
| `supervisorPssKb` | {'int': 5743} |
| `uaGovernorPssKb` | {'int': 5743} |
| `unrecognizedNodeProcesses` | {'int': 5743} |
| `unrecognizedNodePssKb` | {'int': 5743} |
| `webBotAuthPssKb` | {'int': 5743} |
| `windowRouterPssKb` | {'int': 5743} |
| `xfcePanelPssKb` | {'int': 5743} |
| `xvfbPssKb` | {'int': 5743} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1279} |
| `kind` | {'str': 1279} |
| `source` | {'str': 1279} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5743 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
