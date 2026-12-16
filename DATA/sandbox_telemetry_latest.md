# sandbox_telemetry_parse — 2026-12-16 19:31:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3951599 lines=8609
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3853 |
| `process_role_sample` | 3853 |
| `store_fuse_start` | 893 |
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
| `chromeBrowserPssKb` | {'int': 3853} |
| `chromeGpuPssKb` | {'int': 3853} |
| `chromeOtherPssKb` | {'int': 3853} |
| `chromeProcesses` | {'int': 3853} |
| `chromeProfiles` | {'int': 3853} |
| `chromeRendererMaxPssKb` | {'int': 3853} |
| `chromeRendererPssKb` | {'int': 3853} |
| `chromeRenderers` | {'int': 3853} |
| `chromeTabs` | {'int': 3853} |
| `chromeTabsProbedProfiles` | {'int': 3853} |
| `chromeUtilityPssKb` | {'int': 3853} |
| `desktopPssKb` | {'int': 3853} |
| `hostPssKb` | {'int': 3853} |
| `kind` | {'str': 3853} |
| `memAvailableKb` | {'int': 3853} |
| `memTotalKb` | {'int': 3853} |
| `otherPssKb` | {'int': 3853} |
| `processes` | {'int': 3853} |
| `pssFallbackProcesses` | {'int': 3853} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3853} |
| `boundedLogPssKb` | {'int': 3853} |
| `boxNodeOtherPssKb` | {'int': 3853} |
| `cookiePersistPssKb` | {'int': 3853} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3853} |
| `execDaemonWindowProcesses` | {'int': 3853} |
| `execDaemonWindowPssKb` | {'int': 3853} |
| `kind` | {'str': 3853} |
| `playwrightServerPssKb` | {'int': 3853} |
| `playwrightWorkerPssKb` | {'int': 3853} |
| `sandHostPssKb` | {'int': 3853} |
| `sessionSyncPssKb` | {'int': 3853} |
| `supervisorPssKb` | {'int': 3853} |
| `uaGovernorPssKb` | {'int': 3853} |
| `unrecognizedNodeProcesses` | {'int': 3853} |
| `unrecognizedNodePssKb` | {'int': 3853} |
| `webBotAuthPssKb` | {'int': 3853} |
| `windowRouterPssKb` | {'int': 3853} |
| `xfcePanelPssKb` | {'int': 3853} |
| `xvfbPssKb` | {'int': 3853} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 893} |
| `kind` | {'str': 893} |
| `source` | {'str': 893} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3853 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
