# sandbox_telemetry_parse — 2026-12-22 09:54:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7454658 lines=16170
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7274 |
| `process_role_sample` | 7274 |
| `store_fuse_start` | 1610 |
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
| `chromeBrowserPssKb` | {'int': 7274} |
| `chromeGpuPssKb` | {'int': 7274} |
| `chromeOtherPssKb` | {'int': 7274} |
| `chromeProcesses` | {'int': 7274} |
| `chromeProfiles` | {'int': 7274} |
| `chromeRendererMaxPssKb` | {'int': 7274} |
| `chromeRendererPssKb` | {'int': 7274} |
| `chromeRenderers` | {'int': 7274} |
| `chromeTabs` | {'int': 7274} |
| `chromeTabsProbedProfiles` | {'int': 7274} |
| `chromeUtilityPssKb` | {'int': 7274} |
| `desktopPssKb` | {'int': 7274} |
| `hostPssKb` | {'int': 7274} |
| `kind` | {'str': 7274} |
| `memAvailableKb` | {'int': 7274} |
| `memTotalKb` | {'int': 7274} |
| `otherPssKb` | {'int': 7274} |
| `processes` | {'int': 7274} |
| `pssFallbackProcesses` | {'int': 7274} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7274} |
| `boundedLogPssKb` | {'int': 7274} |
| `boxNodeOtherPssKb` | {'int': 7274} |
| `cookiePersistPssKb` | {'int': 7274} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7274} |
| `execDaemonWindowProcesses` | {'int': 7274} |
| `execDaemonWindowPssKb` | {'int': 7274} |
| `kind` | {'str': 7274} |
| `playwrightServerPssKb` | {'int': 7274} |
| `playwrightWorkerPssKb` | {'int': 7274} |
| `sandHostPssKb` | {'int': 7274} |
| `sessionSyncPssKb` | {'int': 7274} |
| `supervisorPssKb` | {'int': 7274} |
| `uaGovernorPssKb` | {'int': 7274} |
| `unrecognizedNodeProcesses` | {'int': 7274} |
| `unrecognizedNodePssKb` | {'int': 7274} |
| `webBotAuthPssKb` | {'int': 7274} |
| `windowRouterPssKb` | {'int': 7274} |
| `xfcePanelPssKb` | {'int': 7274} |
| `xvfbPssKb` | {'int': 7274} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1610} |
| `kind` | {'str': 1610} |
| `source` | {'str': 1610} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7274 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
