# sandbox_telemetry_parse — 2026-12-22 10:31:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7476267 lines=16217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7295 |
| `process_role_sample` | 7295 |
| `store_fuse_start` | 1615 |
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
| `chromeBrowserPssKb` | {'int': 7295} |
| `chromeGpuPssKb` | {'int': 7295} |
| `chromeOtherPssKb` | {'int': 7295} |
| `chromeProcesses` | {'int': 7295} |
| `chromeProfiles` | {'int': 7295} |
| `chromeRendererMaxPssKb` | {'int': 7295} |
| `chromeRendererPssKb` | {'int': 7295} |
| `chromeRenderers` | {'int': 7295} |
| `chromeTabs` | {'int': 7295} |
| `chromeTabsProbedProfiles` | {'int': 7295} |
| `chromeUtilityPssKb` | {'int': 7295} |
| `desktopPssKb` | {'int': 7295} |
| `hostPssKb` | {'int': 7295} |
| `kind` | {'str': 7295} |
| `memAvailableKb` | {'int': 7295} |
| `memTotalKb` | {'int': 7295} |
| `otherPssKb` | {'int': 7295} |
| `processes` | {'int': 7295} |
| `pssFallbackProcesses` | {'int': 7295} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7295} |
| `boundedLogPssKb` | {'int': 7295} |
| `boxNodeOtherPssKb` | {'int': 7295} |
| `cookiePersistPssKb` | {'int': 7295} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7295} |
| `execDaemonWindowProcesses` | {'int': 7295} |
| `execDaemonWindowPssKb` | {'int': 7295} |
| `kind` | {'str': 7295} |
| `playwrightServerPssKb` | {'int': 7295} |
| `playwrightWorkerPssKb` | {'int': 7295} |
| `sandHostPssKb` | {'int': 7295} |
| `sessionSyncPssKb` | {'int': 7295} |
| `supervisorPssKb` | {'int': 7295} |
| `uaGovernorPssKb` | {'int': 7295} |
| `unrecognizedNodeProcesses` | {'int': 7295} |
| `unrecognizedNodePssKb` | {'int': 7295} |
| `webBotAuthPssKb` | {'int': 7295} |
| `windowRouterPssKb` | {'int': 7295} |
| `xfcePanelPssKb` | {'int': 7295} |
| `xvfbPssKb` | {'int': 7295} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1615} |
| `kind` | {'str': 1615} |
| `source` | {'str': 1615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7295 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
