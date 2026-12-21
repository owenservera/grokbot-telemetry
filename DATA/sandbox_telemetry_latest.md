# sandbox_telemetry_parse — 2026-12-21 20:58:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6910838 lines=14986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6743 |
| `process_role_sample` | 6743 |
| `store_fuse_start` | 1488 |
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
| `chromeBrowserPssKb` | {'int': 6743} |
| `chromeGpuPssKb` | {'int': 6743} |
| `chromeOtherPssKb` | {'int': 6743} |
| `chromeProcesses` | {'int': 6743} |
| `chromeProfiles` | {'int': 6743} |
| `chromeRendererMaxPssKb` | {'int': 6743} |
| `chromeRendererPssKb` | {'int': 6743} |
| `chromeRenderers` | {'int': 6743} |
| `chromeTabs` | {'int': 6743} |
| `chromeTabsProbedProfiles` | {'int': 6743} |
| `chromeUtilityPssKb` | {'int': 6743} |
| `desktopPssKb` | {'int': 6743} |
| `hostPssKb` | {'int': 6743} |
| `kind` | {'str': 6743} |
| `memAvailableKb` | {'int': 6743} |
| `memTotalKb` | {'int': 6743} |
| `otherPssKb` | {'int': 6743} |
| `processes` | {'int': 6743} |
| `pssFallbackProcesses` | {'int': 6743} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6743} |
| `boundedLogPssKb` | {'int': 6743} |
| `boxNodeOtherPssKb` | {'int': 6743} |
| `cookiePersistPssKb` | {'int': 6743} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6743} |
| `execDaemonWindowProcesses` | {'int': 6743} |
| `execDaemonWindowPssKb` | {'int': 6743} |
| `kind` | {'str': 6743} |
| `playwrightServerPssKb` | {'int': 6743} |
| `playwrightWorkerPssKb` | {'int': 6743} |
| `sandHostPssKb` | {'int': 6743} |
| `sessionSyncPssKb` | {'int': 6743} |
| `supervisorPssKb` | {'int': 6743} |
| `uaGovernorPssKb` | {'int': 6743} |
| `unrecognizedNodeProcesses` | {'int': 6743} |
| `unrecognizedNodePssKb` | {'int': 6743} |
| `webBotAuthPssKb` | {'int': 6743} |
| `windowRouterPssKb` | {'int': 6743} |
| `xfcePanelPssKb` | {'int': 6743} |
| `xvfbPssKb` | {'int': 6743} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1488} |
| `kind` | {'str': 1488} |
| `source` | {'str': 1488} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6743 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
