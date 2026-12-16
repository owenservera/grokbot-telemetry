# sandbox_telemetry_parse — 2026-12-16 11:25:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3575853 lines=7814
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3486 |
| `process_role_sample` | 3486 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3486} |
| `chromeGpuPssKb` | {'int': 3486} |
| `chromeOtherPssKb` | {'int': 3486} |
| `chromeProcesses` | {'int': 3486} |
| `chromeProfiles` | {'int': 3486} |
| `chromeRendererMaxPssKb` | {'int': 3486} |
| `chromeRendererPssKb` | {'int': 3486} |
| `chromeRenderers` | {'int': 3486} |
| `chromeTabs` | {'int': 3486} |
| `chromeTabsProbedProfiles` | {'int': 3486} |
| `chromeUtilityPssKb` | {'int': 3486} |
| `desktopPssKb` | {'int': 3486} |
| `hostPssKb` | {'int': 3486} |
| `kind` | {'str': 3486} |
| `memAvailableKb` | {'int': 3486} |
| `memTotalKb` | {'int': 3486} |
| `otherPssKb` | {'int': 3486} |
| `processes` | {'int': 3486} |
| `pssFallbackProcesses` | {'int': 3486} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3486} |
| `boundedLogPssKb` | {'int': 3486} |
| `boxNodeOtherPssKb` | {'int': 3486} |
| `cookiePersistPssKb` | {'int': 3486} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3486} |
| `execDaemonWindowProcesses` | {'int': 3486} |
| `execDaemonWindowPssKb` | {'int': 3486} |
| `kind` | {'str': 3486} |
| `playwrightServerPssKb` | {'int': 3486} |
| `playwrightWorkerPssKb` | {'int': 3486} |
| `sandHostPssKb` | {'int': 3486} |
| `sessionSyncPssKb` | {'int': 3486} |
| `supervisorPssKb` | {'int': 3486} |
| `uaGovernorPssKb` | {'int': 3486} |
| `unrecognizedNodeProcesses` | {'int': 3486} |
| `unrecognizedNodePssKb` | {'int': 3486} |
| `webBotAuthPssKb` | {'int': 3486} |
| `windowRouterPssKb` | {'int': 3486} |
| `xfcePanelPssKb` | {'int': 3486} |
| `xvfbPssKb` | {'int': 3486} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3486 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
