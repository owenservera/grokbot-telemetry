# sandbox_telemetry_parse — 2026-12-22 08:36:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7404142 lines=16059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7225 |
| `process_role_sample` | 7225 |
| `store_fuse_start` | 1597 |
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
| `chromeBrowserPssKb` | {'int': 7225} |
| `chromeGpuPssKb` | {'int': 7225} |
| `chromeOtherPssKb` | {'int': 7225} |
| `chromeProcesses` | {'int': 7225} |
| `chromeProfiles` | {'int': 7225} |
| `chromeRendererMaxPssKb` | {'int': 7225} |
| `chromeRendererPssKb` | {'int': 7225} |
| `chromeRenderers` | {'int': 7225} |
| `chromeTabs` | {'int': 7225} |
| `chromeTabsProbedProfiles` | {'int': 7225} |
| `chromeUtilityPssKb` | {'int': 7225} |
| `desktopPssKb` | {'int': 7225} |
| `hostPssKb` | {'int': 7225} |
| `kind` | {'str': 7225} |
| `memAvailableKb` | {'int': 7225} |
| `memTotalKb` | {'int': 7225} |
| `otherPssKb` | {'int': 7225} |
| `processes` | {'int': 7225} |
| `pssFallbackProcesses` | {'int': 7225} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7225} |
| `boundedLogPssKb` | {'int': 7225} |
| `boxNodeOtherPssKb` | {'int': 7225} |
| `cookiePersistPssKb` | {'int': 7225} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7225} |
| `execDaemonWindowProcesses` | {'int': 7225} |
| `execDaemonWindowPssKb` | {'int': 7225} |
| `kind` | {'str': 7225} |
| `playwrightServerPssKb` | {'int': 7225} |
| `playwrightWorkerPssKb` | {'int': 7225} |
| `sandHostPssKb` | {'int': 7225} |
| `sessionSyncPssKb` | {'int': 7225} |
| `supervisorPssKb` | {'int': 7225} |
| `uaGovernorPssKb` | {'int': 7225} |
| `unrecognizedNodeProcesses` | {'int': 7225} |
| `unrecognizedNodePssKb` | {'int': 7225} |
| `webBotAuthPssKb` | {'int': 7225} |
| `windowRouterPssKb` | {'int': 7225} |
| `xfcePanelPssKb` | {'int': 7225} |
| `xvfbPssKb` | {'int': 7225} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1597} |
| `kind` | {'str': 1597} |
| `source` | {'str': 1597} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7225 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
