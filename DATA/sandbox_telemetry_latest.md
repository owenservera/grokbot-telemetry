# sandbox_telemetry_parse — 2026-12-21 23:42:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7036275 lines=15255
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6866 |
| `process_role_sample` | 6866 |
| `store_fuse_start` | 1511 |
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
| `chromeBrowserPssKb` | {'int': 6866} |
| `chromeGpuPssKb` | {'int': 6866} |
| `chromeOtherPssKb` | {'int': 6866} |
| `chromeProcesses` | {'int': 6866} |
| `chromeProfiles` | {'int': 6866} |
| `chromeRendererMaxPssKb` | {'int': 6866} |
| `chromeRendererPssKb` | {'int': 6866} |
| `chromeRenderers` | {'int': 6866} |
| `chromeTabs` | {'int': 6866} |
| `chromeTabsProbedProfiles` | {'int': 6866} |
| `chromeUtilityPssKb` | {'int': 6866} |
| `desktopPssKb` | {'int': 6866} |
| `hostPssKb` | {'int': 6866} |
| `kind` | {'str': 6866} |
| `memAvailableKb` | {'int': 6866} |
| `memTotalKb` | {'int': 6866} |
| `otherPssKb` | {'int': 6866} |
| `processes` | {'int': 6866} |
| `pssFallbackProcesses` | {'int': 6866} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6866} |
| `boundedLogPssKb` | {'int': 6866} |
| `boxNodeOtherPssKb` | {'int': 6866} |
| `cookiePersistPssKb` | {'int': 6866} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6866} |
| `execDaemonWindowProcesses` | {'int': 6866} |
| `execDaemonWindowPssKb` | {'int': 6866} |
| `kind` | {'str': 6866} |
| `playwrightServerPssKb` | {'int': 6866} |
| `playwrightWorkerPssKb` | {'int': 6866} |
| `sandHostPssKb` | {'int': 6866} |
| `sessionSyncPssKb` | {'int': 6866} |
| `supervisorPssKb` | {'int': 6866} |
| `uaGovernorPssKb` | {'int': 6866} |
| `unrecognizedNodeProcesses` | {'int': 6866} |
| `unrecognizedNodePssKb` | {'int': 6866} |
| `webBotAuthPssKb` | {'int': 6866} |
| `windowRouterPssKb` | {'int': 6866} |
| `xfcePanelPssKb` | {'int': 6866} |
| `xvfbPssKb` | {'int': 6866} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1511} |
| `kind` | {'str': 1511} |
| `source` | {'str': 1511} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6866 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
